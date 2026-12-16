---
name: schedule-post
description: Write one social media post and save it as a draft, schedule it or publish it with PostDaba, on one or several channels. Use when the user wants to post, draft, schedule or publish something on LinkedIn, Instagram, Facebook, X, Threads, TikTok, YouTube, Pinterest or another social network.
---

# Write and schedule a post with PostDaba

Use the PostDaba connector's tools. If they aren't available, ask the user to connect PostDaba, then stop.

1. List the channels with `integrationList`. If the user didn't say which ones to use, ask. Only use channels on that list. If the one they want isn't there, offer the link from `integrationConnectTool`.
2. Read each channel's rules with `integrationSchema` before writing: the length, the media it needs and its required settings. When a setting needs an id, get it with `triggerTool`.
3. Write one version per network. Don't copy the same text everywhere: fit each network's length and style. Use only facts the user gave you, and ask for what is missing.
4. Show the posts to the user: the channel, the text, the media, and the date and time with the time zone.
5. Save them with `integrationSchedulePostTool`:
   - `draft` unless the user clearly asked to schedule or publish.
   - `schedule` only after the user confirmed the date, the time and the time zone. The tool takes UTC, so convert it and say both times.
   - `now` only when the user asked to publish right away and approved the final text.
6. Give the preview link of each post, and say whether it is a draft, scheduled or published.

## Media

- A picture or video at a public https address: copy it with `uploadFromUrlTool`, then attach the address it returns.
- A file on the user's device: open the upload card with `uploadWidgetTool`.
- A file used before: find it with `mediaListTool` instead of uploading it again.

## Good to know

- No tool changes a post's text or time. To change them, the user edits the post in PostDaba, or you delete it and make it again once they agree.
- If the result has `errors`, fix what they describe and try again once. If it fails again, show the error to the user.
- If PostDaba says the hourly limit for AI assistants is reached, say when it resets and stop calling PostDaba until then.
