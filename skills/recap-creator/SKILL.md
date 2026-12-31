---
name: recap-creator
description: "What a creator makes, what works best for them, and what to borrow. Use when the user asks for a recap, breakdown or report on one creator or competitor."
---

# Recap a creator

Use the VideoDatabase tools.

1. Take the creator the user named. If they named none, ask for the username and stop there.
2. Call `list_creator_videos` with that exact username, sorted by post_date, limit 50. If nothing comes back, say we have no analyzed videos of theirs and offer to analyze a link.
3. Call it again sorted by outlier_score, limit 10, and `get_video` on the top 3 to read their hooks and structure.
4. Write the recap: what they make and for whom; the 3 videos that beat their usual numbers most and why; the hooks, formats and topics they repeat, with counts; what changed lately, if anything did.
5. Finish with three things worth borrowing and one that probably only works for them.
6. Say how many videos the recap is based on. VideoDatabase holds their strongest posts, not every post, so don't claim how often they post.

Rules:
- Use only what the tools return. Never invent a video, a number or a quote.
- Give every video its `[VDB] | [IG/TT]` links. For the user's own posts, link post_url.
- Very high views with engagement under about 0.5% can mean paid views. Don't rest an idea or a pattern on such a video alone.
- A good idea works on Instagram and TikTok alike. Give one set of ideas and patterns; never split or label them by platform.
- Keep it short enough to read in a minute, in plain words.
- If a tool returns nothing or says it is not on the plan, say so in one line and carry on with the rest.
