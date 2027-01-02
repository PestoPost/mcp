---
name: plan-week
description: Plan a week or a month of social media posts in Pestopost, from the empty days to finished posts. Use when the user asks for a content plan, a content calendar, post ideas for a period, or does not know what to post.
---

1. Call `get_workspace`, `get_brand` and `get_calendar` for the period. Use only accounts that are connected.
2. Call `find_ideas` for ideas the user saved, and `get_insights` for what worked before. With few posts, say that the numbers prove nothing yet.
3. Ask once for what is missing: news, offers and dates of the period, and how many posts the user can keep up.
4. Show the plan first: day, account, subject and the reason for each post. Leave days empty when there is nothing true to say. Wait for the user's yes.
5. Write a version for each network in the brand voice. Use only facts the user gave, and never invent numbers, customers or quotes.
6. Call `get_posting_times` for free times, then `check_posts`, and repair what it reports.
7. Call `create_drafts`, then `schedule_posts` if the user wants them scheduled. Keep ideas that were not used with `save_ideas`.
8. Give the review link, and say how many posts wait, where and when.

Call a post scheduled or published only when its state says so.
