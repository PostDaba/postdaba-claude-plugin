---
name: review-results
description: Review how social media channels and posts did, from PostDaba's analytics, and suggest what to post next. Use when the user asks for a performance report, their best posts, how a channel is growing, or what worked this week or month.
---

# Review your results with PostDaba

Use the PostDaba connector's tools. If they aren't available, ask the user to connect PostDaba, then stop. This review only reads.

1. Agree on the channels and the period: the last 30 days if the user didn't say. List the channels with `integrationList`.
2. Read each channel's numbers with `integrationAnalyticsTool`.
3. List the published posts of the period with `postsListTool`, then read the numbers of each with `postAnalyticsTool`. With many posts, start with the 20 most recent and say so: each workspace has an hourly limit on what AI assistants can do.
4. Report:
   - one table of the channels: the metrics the network gives, and how they changed over the period
   - the three posts that did best and the three that did least well, with their numbers and a link
   - what the best ones share: topic, format, length, day or time
5. End with two or three ideas for the next posts, each tied to something in the numbers.

## Be honest with the numbers

- Networks count different things. Compare a channel with itself over time, not one network with another.
- An empty answer means the network gives no analytics, has none for the period, or the channel must be connected again in PostDaba. Say which channels have no numbers. Never fill a gap with a guess.
- With only a few posts, say it is too early to see a pattern.
