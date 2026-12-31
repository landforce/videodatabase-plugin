---
name: what-to-make-next
description: "Three to five video ideas ranked for the user's own account, each backed by real videos. Use when the user asks what to post, film or make next."
---

# What should I make next?

Use the VideoDatabase tools.

1. Call `get_my_stats` with days 90. If it returns more than one account of the same person or brand, treat them as one: put the recent_best posts of all of them in one list, strongest first by times_usual, and count the same video posted on both platforms once, with its higher times_usual. (If the accounts are clearly different people or brands, ask which one to plan for.) Those are the strongest of their newest 30 posts per account, which can be older than 90 days. Note which formats, hooks and topics beat the account's usual numbers, and say how far back that evidence goes (recent_best.covers.since).
2. Call `summarize_followed_accounts` to see what is working for the accounts they follow.
3. Settle the niche: the one the user named, else what their own posts are about. If neither tells you, ask one short question and stop there.
4. Call `search_videos` for that niche, sorted by outlier_score, posted in the last 90 days. If results are thin, search a close subject.
5. Write 3 to 5 ideas, best bet first. For each: a working title, the opening line to say, the format, why it should work for this account (name the evidence), and the one or two real videos it comes from.
6. Finish by offering to write the full script for the one they pick.

Rules:
- Use only what the tools return. Never invent a video, a number or a quote.
- Give every video its `[VDB] | [IG/TT]` links. For the user's own posts, link post_url.
- Very high views with engagement under about 0.5% can mean paid views. Don't rest an idea or a pattern on such a video alone.
- A good idea works on Instagram and TikTok alike. Give one set of ideas and patterns; never split or label them by platform.
- Keep it short enough to read in a minute, in plain words.
- If a tool returns nothing or says it is not on the plan, say so in one line and carry on with the rest.
