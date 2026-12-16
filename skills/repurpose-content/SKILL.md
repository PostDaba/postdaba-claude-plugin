---
name: repurpose-content
description: Turn an article, newsletter, transcript, product update, document or web page into social media posts for each network, and save them as drafts in PostDaba. Use when the user shares long content and wants posts from it, or asks to repurpose, reuse or promote something they wrote.
---

# Turn one piece of content into posts with PostDaba

Use the PostDaba connector's tools. If they aren't available, ask the user to connect PostDaba, then stop.

1. Read the whole content first. If you can't open a link, ask the user to paste the text.
2. Pick the 3 to 5 ideas that stand alone: a result, a lesson, a useful step, a strong quote, a question. Show them in one line each and let the user choose, unless they already said how many posts they want.
3. List the channels with `integrationList` and agree on which ones to use.
4. Read each network's rules with `integrationSchema`, then write one version per network. Open with the idea, not with "New article". Keep the author's voice and words where you can.
5. Stay true to the source: no numbers, quotes or claims that aren't in it. Quote people exactly, with their name.
6. Add the link to the original where the network handles links well. If the user wants, put it in the first comment: in `integrationSchedulePostTool`, the first item of `postsAndComments` is the post and the next ones are comments.
7. Save the posts as drafts with `integrationSchedulePostTool` (`type`: `draft`), spread over the days the user chose, in UTC. Give the preview links.

For content someone else wrote, credit the author and summarize it in your own words rather than copying it.
