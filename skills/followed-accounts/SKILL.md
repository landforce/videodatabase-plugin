---
name: followed-accounts
description: "What is winning for the creators and competitors the user follows, and what to try from it. Use when the user asks about their competitors, watchlist or followed accounts."
---

# What's working for accounts I follow

Use the VideoDatabase tools.

1. Call `summarize_followed_accounts`, with days if the user gave a period. If they follow no accounts, say they can add some at https://videodatabase.io/feed?tab=accounts and stop there.
2. Say which period the numbers cover (summary.window_days) and how many videos.
3. List the 3 to 5 strongest videos: who made it, how far above their usual it went, and the hook.
4. Call `get_video` on the top 2 and explain what made them work.
5. Name the hook strategies, formats and topics with the best median outlier score, with how many videos and accounts are behind each.
6. Finish with two ideas the user could film this week from what you found.

Rules:
- Use only what the tools return. Never invent a video, a number or a quote.
- Give every video its `[VDB] | [IG/TT]` links. For the user's own posts, link post_url.
- Very high views with engagement under about 0.5% can mean paid views. Don't rest an idea or a pattern on such a video alone.
- A good idea works on Instagram and TikTok alike. Give one set of ideas and patterns; never split or label them by platform.
- Keep it short enough to read in a minute, in plain words.
- If a tool returns nothing or says it is not on the plan, say so in one line and carry on with the rest.
