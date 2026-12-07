# 042 Events that already started are kept

The sources stop returning old items (the portal's lectures, for one). Counting those as deletions removed history and, once they passed 30%, refused every run, so nothing new was written either.

**Decided** (owner: keep them all)

- An event of ours whose start is not in the future is never deleted, also with `--force`.
- The deletion limit (decision 001) is a share of the events that have not started yet.
- An all-day event starts at midnight in the configured zone. An event without a readable start follows the old rule.
- A past event that the source still returns is updated as before.

**Consequences:** an item removed or cancelled after it started stays in the calendar. With few upcoming events, one cancellation can exceed the limit.
