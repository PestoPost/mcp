---
name: review-results
description: Review how social media posts performed in Pestopost, and say what to do next. Use when the user asks what works, how last week or month went, when to post, how they compare with competitors, or needs a report.
---

1. Call `get_insights` for the period, and `get_results` for what was published and what failed.
2. Look closer at the best and the weakest posts with `get_post_insights`, which compares a post with others of the same age.
3. Call `get_posting_times` when the user asks about times, and `get_competitors` when they ask about others.
4. A number that is absent was not reported. It is not zero, so say so.
5. Keep facts and guesses apart. One good post is not a pattern. With fewer than about ten posts to compare, say that it may be luck.
6. Compare networks by each account's own usual post, not with each other.
7. Write the report: what happened, compared with the period before, the best posts with links, what failed and its repair, and up to three things to try next.
8. Offer to plan the next posts from it.
