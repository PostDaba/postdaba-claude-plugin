---
name: check-calendar
description: Review a PostDaba content calendar. Shows what is planned, finds empty days, posts too close together, drafts whose date has come, and posts that failed to publish with the reason. Use when the user asks what is scheduled, what is missing, why a post didn't go out, or wants their calendar checked.
---

# Check the calendar in PostDaba

Use the PostDaba connector's tools. If they aren't available, ask the user to connect PostDaba, then stop. This check only reads: change nothing until the user asks.

1. Agree on the period: the next 7 days if the user didn't say. Ask for their time zone if you don't know it.
2. Read the posts with `postsListTool`. Its dates are in UTC, so show them in the user's time zone. Start 7 days earlier to catch posts that failed.
3. Show what is planned as a table: day, time, channel, state and first line. `QUEUE` means scheduled.
4. Then list what needs attention, the most urgent first:
   - **Failed** (`ERROR`): the channel, the date and the error in plain words, with what to do next. If it says the channel must be connected again, say that this is done in PostDaba.
   - **Drafts whose date has passed or comes within a day:** a draft is never published by itself.
   - **Empty days** on channels that usually post.
   - **Posts too close together** on the same channel, or the same text twice.
5. Offer the next step in one line, for example filling the empty days with drafts.

Before deleting a post with `deletePostTool`, name it and get a clear yes. Deleting a published post removes it from PostDaba only: it stays on the social network.
