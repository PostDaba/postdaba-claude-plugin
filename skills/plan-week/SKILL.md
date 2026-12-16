---
name: plan-week
description: Plan a week (or any period) of social media posts with PostDaba and save them as drafts in the content calendar. Use when the user asks for a content plan, a posting schedule, a series of posts, a week or month of content, or ideas to fill their calendar.
---

# Plan a week of posts with PostDaba

Use the PostDaba connector's tools. If they aren't available, ask the user to connect PostDaba, then stop.

1. Agree on the brief. Ask only for what the user hasn't said: the channels, the dates, the time zone, how many posts, and the topics or news to cover.
2. List the channels with `integrationList`, and what is already planned in that period with `postsListTool`. Build around it: don't plan two posts on one channel at the same time, and don't repeat a post that is already there.
3. If the user has past posts, look at what did well: `postsListTool` for the last 30 days, then `postAnalyticsTool` for a few published posts. Say in one line what you took from it. Skip this when there is no data, and never invent numbers.
4. Show the plan as a table before saving anything: day, time and time zone, channel, topic, first line. Mix the kinds of post (for example news, advice, behind the scenes, a question). Ask the user to approve or change it.
5. Read each network's rules with `integrationSchema`, then write the posts, one version per network.
6. Save everything as drafts with `integrationSchedulePostTool` (`type`: `draft`) at the agreed dates, converted to UTC. One call can hold several posts.
7. Sum up: how many drafts, on which days, with their preview links, and which ones still need a picture or a fact from the user.

Schedule them only if the user asks after seeing the drafts. No tool turns a draft into a scheduled post: the user schedules it in PostDaba, or you delete the draft and make the post again as `schedule` once they agree.

Use only facts the user gave you. Leave a clear gap such as [date of the workshop] rather than guessing.
