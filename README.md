# Pestopost

Plan, write, check and schedule social media posts from Claude. Claude prepares the posts, and you approve them on one page.

- **Service:** [pestopost.com](https://pestopost.com), by Digital Socket, LLC
- **Connection:** one remote server at https://pestopost.com/mcp
- **Sign-in:** in your browser, with your Pestopost account
- **Tools:** 35
- **Price:** part of every plan, including Free

[Website](https://pestopost.com/social-media-mcp) · [Documentation](https://pestopost.com/docs/mcp) · [Privacy](https://pestopost.com/privacy)

You need a Pestopost account. The first time Claude uses Pestopost, your browser opens so that you can sign in and press Allow.

## Try it

> Use Pestopost. Show me what needs me today, then plan three posts for next week in my brand voice and send them to me for approval.

> Show me what went live this week, with the links.

> Move Thursday's post to Friday morning.

## Six ready ways to work

| Skill | What it does |
| --- | --- |
| Schedule posts | Drafts, adapts and schedules posts |
| Plan a week | Goes from empty days to finished posts |
| Repurpose content | Turns an article or notes into posts for each network |
| Answer comments | Prepares answers for you to read and send |
| Review results | Says what worked and what to try next |
| Set the brand voice | Learns how you write and suggests it as your voice |

## You stay in control

Each connected account has a mode that only you can change:

| Mode       | What happens                                                          |
| ---------- | --------------------------------------------------------------------- |
| Draft only | The assistant writes drafts. You schedule them.                       |
| Ask me     | The assistant plans posts, and each one waits for your approval.      |
| Autopilot  | Posts the assistant plans go out at their time. With Plus and Pro.    |

No tool can approve a post, send an answer to a comment, read private messages, connect an account or change a mode. You do that in Pestopost yourself.

## Good to know

- The plugin is plain text. It runs no code on your computer and sends no usage data.
- Every tool call goes to Pestopost and acts on your Pestopost account. Pestopost decides which tools exist, so a version of this plugin does not fix the list.
- Posts go out publicly on the accounts you connected, following the mode you chose for each one.

## Tools

### Tools that look

They read your workspace and change nothing.

| Tool                  | What it does                                                               |
| --------------------- | -------------------------------------------------------------------------- |
| `get_workspace`       | Connected accounts, their modes, plan limits and time zone                 |
| `get_attention`       | What waits for you: failed posts, approvals, comments, empty days          |
| `get_calendar`        | The plan day by day                                                        |
| `get_posting_times`   | Weekly posting times and the next free ones                                |
| `get_brand`           | Voice, audience, words to avoid and notes                                  |
| `get_network_rules`   | Limits of each connected network                                           |
| `check_posts`         | Checks posts without saving them                                           |
| `find_profiles`       | Looks up a username to mention                                             |
| `get_account_choices` | Whether a TikTok account takes more posts now, and how long videos may be  |
| `find_posts`          | Finds posts by state, account, words or day                                |
| `get_results`         | What was published, with links, and what failed and why                    |
| `get_insights`        | How posts performed in a period                                            |
| `get_post_insights`   | How one post is doing on each account                                      |
| `find_media`          | Images and videos in the workspace                                         |
| `view_media`          | Shows images, or a still from a video                                      |
| `get_import`          | Progress of an import from another tool                                    |
| `connect_account`     | Returns the page where you connect an account yourself                     |
| `find_ideas`          | Ideas saved for later posts                                                |
| `get_snippets`        | Saved hashtags, signatures, templates and replies                          |
| `get_competitors`     | Compares your accounts with competitors                                    |
| `find_mentions`       | Public posts that name your brand                                          |
| `find_comments`       | Public comments and mentions that wait for an answer                       |

### Tools that add

They make something new and leave what is there as it is.

| Tool                 | What it does                                                |
| -------------------- | ----------------------------------------------------------- |
| `create_drafts`      | Saves up to 30 posts as drafts                              |
| `import_posts`       | Brings posts from another scheduling tool                   |
| `save_brand`         | Suggests changes to the brand voice, for you to confirm     |
| `add_media`          | Adds an image or a video                                    |
| `create_upload_page` | Returns a private page to upload photos and videos          |
| `save_ideas`         | Saves up to 30 ideas                                        |

### Tools that change

They change something that exists. Most AI apps ask you before they use one.

| Tool               | What it does                                                          |
| ------------------ | --------------------------------------------------------------------- |
| `schedule_posts`   | Schedules, moves or publishes posts, following the mode of the account |
| `unschedule_posts` | Moves posts back to drafts                                            |
| `edit_posts`       | Changes posts that are not published                                  |
| `cancel_posts`     | Cancels drafts and scheduled posts                                    |
| `describe_media`   | Saves image descriptions for people who cannot see them               |
| `edit_ideas`       | Changes saved ideas                                                   |
| `draft_answers`    | Prepares answers to comments, for you to send                         |

Every field of every tool is in the [documentation](https://pestopost.com/docs/mcp).

## Help

Write to support@pestopost.com. For a security problem, write to security@pestopost.com.

## License

The files of this plugin are under the MIT License. The Pestopost name and logo belong to Digital Socket, LLC and are not covered by it. The Pestopost service has its own [terms](https://pestopost.com/terms).
