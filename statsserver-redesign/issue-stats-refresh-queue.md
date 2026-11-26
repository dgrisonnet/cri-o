# statsserver: refresh stats from a next-due queue instead of a periodic full pass

## Summary

With `collection_period > 0`, refresh each sandbox when its last sample
reaches `collection_period` of age, using a priority queue served by a bounded
pool of workers. This replaces the periodic pass over every sandbox. Each
sandbox gets refreshed on its own cadence, I/O is spread evenly across the
period, and under load all sandboxes age at the same rate instead of the same
ones always lagging.

## Current behavior

[`updateLoop`](https://github.com/cri-o/cri-o/blob/main/internal/lib/statsserver/stats_server.go)
waits `collection_period`, then `update()` refreshes every sandbox from
`ListSandboxes()` serially under `ss.mutex`. `ListSandboxes()` is sorted by
creation time.

As a result:

- **The real interval is `collection_period` plus the pass duration.** The
  wait only starts once the pass ends, so the cadence drifts as the node fills
  up. #10413 measured a pass at about 1.9s for 280 sandboxes, before any slow
  disk walk.
- **Freshness depends on position in the list.** The newest sandboxes are
  always sampled first and the oldest last, up to a full pass later. A sample
  can be served up to `collection_period` + pass duration old.
- **I/O comes in bursts.** Every sandbox is read in one burst, then nothing
  happens for a whole period.
- **One slow sandbox delays all the ones after it** for that pass.

Parallelizing the pass (#10413) shortens it, but still dispatches in the same
order, in bursts, and only once the previous pass is done.

## Proposal

Keep one priority queue of sandboxes, ordered by next-due time. A sandbox is
due when its last published sample is `collection_period` old. A bounded pool
of workers always takes the sandbox that is due earliest.

```go
type refreshQueue struct {
	mu    sync.Mutex
	heap  dueHeap            // sandbox ID → next due time, earliest first
	wake  chan struct{}
}

func (ss *StatsServer) worker(ctx context.Context, q *refreshQueue) {
	for {
		sb, err := q.popDue(ctx)      // blocks until the earliest entry is due
		if err != nil {
			return                    // shutdown
		}
		obs, err := ss.collect(ctx, sb)
		switch {
		case err != nil:
			q.push(sb, time.Now().Add(backoff(sb)))  // capped at collection_period
		default:
			ss.publish(sb, obs)
			q.push(sb, obs.Time.Add(ss.collectionPeriod))
		}
	}
}
```

- **New sandbox:** pushed due immediately.
- **Removed sandbox:** removed from the queue.
- **Sandbox being collected:** not in the queue, so it can never be collected
  twice at once.
- **Cache miss collected on demand:** its publish pushes the next-due time
  back, so the queue doesn't immediately re-read it.
- **Age** is measured from the observation time of the published sample, not
  from when the read was dispatched.

### What it changes

| | Periodic pass (today) | Next-due queue |
| --- | --- | --- |
| Enough capacity | Age up to period + pass duration | Age up to about period + one read |
| Overloaded | The same sandboxes always stalest | Oldest first: all sandboxes age evenly, none starves |
| I/O pattern | One burst per period | Spread across the period |
| Slow sandbox | Delays every sandbox after it | Costs one worker |
| New sandbox | Waits for the next pass | Refreshed immediately |
| Failed read | Retried next pass | Retried with capped backoff |

Under overload, the maximum age stays roughly at
sandboxes × read cost ÷ workers. That makes the worker count the one setting
to tune, and something that can be measured.

This is the delaying-workqueue pattern from `client-go`.

## Compatibility

No CRI or config change. `collection_period = 0` (on demand) is unaffected.

## Open questions

1. Worker count: a constant, a function of CPU count, or configurable?
2. Should cache misses and on-demand requests share the worker limit, with a
   reserved slot, or stay outside it?
3. Should CRI stats and CRI metrics get separate queues, so slow metric reads
   (the disk walk) never delay stats?
4. Should it expose metrics such as queue depth and the age of the oldest due
   sandbox?

## Related

- #10413: parallelize the background stats update loop
- #10421: default `collection_period` to 10s
