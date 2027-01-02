---
name: schedule-posts
description: Draft, adapt and schedule social media posts with Pestopost. Use when the user wants to plan, write, schedule, move or cancel posts.
---

1. Call `get_workspace` and `get_brand`. Use only accounts that are connected.
2. If accounts, dates or the time zone are unclear, ask once.
3. Write a version for each network, using only facts the user gave.
4. Call `get_calendar` to see what is already planned at those times.
5. Call `check_posts`, then `create_drafts`, then `schedule_posts`.
6. Give the user the review link, and say how many posts wait, where and when.

Call a post scheduled or published only when its state says so.
