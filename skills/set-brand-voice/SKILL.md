---
name: set-brand-voice
description: Learn how a person or brand writes and suggest it as the brand voice in Pestopost. Use when the user sets up a workspace, wants posts that sound like them, or says that drafts sound wrong or like AI.
---

1. Call `get_brand` to see what is there. Keep what the user wrote themselves, unless they want it changed.
2. Call `find_posts` with the state `published`, and read at least ten of the user's own posts if there are that many. Otherwise ask for a few texts they like.
3. Note what can be seen: length of sentences, openings, emoji, hashtags, how they address people, words that come back, and words they never use.
4. Describe the voice so that another writer could follow it, with short examples from their own posts. "Friendly and professional" describes nobody.
5. Ask for what posts cannot show: the audience, subjects to avoid, and words that must never appear.
6. Write one example post before and after, and let the user correct it.
7. Call `save_brand` with only the fields that change, and give the `review_url`.

Nothing changes until the user confirms it there, so do not say that it is saved.
