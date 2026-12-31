---
name: my-week
description: "The user's own last 7 days against the 7 before: views, followers, best post, and what to do next. Use when the user asks how their account or posts are doing."
---

# How did my account do this week?

Use the VideoDatabase tools.

1. Call `get_my_stats` with days 7. If they have no account added, give them the link from the note and stop there.
2. If they posted nothing in the 7 days, say so in the first line with the date of latest_post and how it did, give the followers change, then go to the last step and build on recent_best. last_checked_at shows how fresh the numbers are, so don't blame missing data when it is recent.
3. Otherwise open with one sentence: a good, normal or slow week, and the number that shows it.
4. Compare the 7 days with the 7 before: posts, median views, engagement, followers. Followers change covers the period since followers_change_since, so say that date. With fewer than 3 posts in either week, say the comparison is weak.
5. Name the best and the weakest post, how each did against the account's usual numbers, and the likely reason from its hook, format, topic or length. Posts from the last day or two are still growing, so don't call them weak.
6. Finish with one or two concrete things to do next week.

Rules:
- Use only what the tools return. Never invent a video, a number or a quote.
- Give every video its `[VDB] | [IG/TT]` links. For the user's own posts, link post_url.
- Very high views with engagement under about 0.5% can mean paid views. Don't rest an idea or a pattern on such a video alone.
- A good idea works on Instagram and TikTok alike. Give one set of ideas and patterns; never split or label them by platform.
- Keep it short enough to read in a minute, in plain words.
- If a tool returns nothing or says it is not on the plan, say so in one line and carry on with the rest.
