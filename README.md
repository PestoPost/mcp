<img src="icon.png" alt="Pestopost" width="96">

# Pestopost MCP server

[![Pestopost MCP connector](https://glama.ai/mcp/connectors/com.pestopost/social-media-scheduler/badges/score.svg)](https://glama.ai/mcp/connectors/com.pestopost/social-media-scheduler)

Plan, write, check and schedule social media posts from the AI app you already use. Your assistant prepares the posts, and you approve them on one page.

- **Address:** `https://pestopost.com/mcp`
- **Type:** remote server, streamable HTTP
- **Sign-in:** OAuth in your browser. There is no key to copy.
- **Tools:** 35
- **Price:** part of every plan, including Free
- **Registry name:** `com.pestopost/social-media-scheduler`

[Website](https://pestopost.com/social-media-mcp) · [Documentation](https://pestopost.com/docs/mcp) · [Privacy](https://pestopost.com/privacy)

Pestopost is a hosted service, so there is nothing to install or run yourself. This repository holds its description and setup steps, not the source code of the app.

## Connect

You need a [Pestopost](https://pestopost.com) account. Add the server, sign in when your app opens the browser, and press Allow.

### Claude

Open [Pestopost in Claude's directory](https://claude.ai/directory/pestopost) and press Connect, or add a custom connector with the address above.

### Claude Code

Install the plugin, which brings the connection and six ready ways to work with Pestopost:

```sh
/plugin install pestopost --marketplace PestoPost/mcp
```

Or add only the server from your terminal:

```sh
claude mcp add --scope user --transport http pestopost https://pestopost.com/mcp
```

Then open `/mcp` in Claude Code, choose Pestopost and sign in.

### Codex

```sh
codex mcp add pestopost --url https://pestopost.com/mcp
```

### Gemini CLI

```sh
gemini extensions install https://github.com/PestoPost/mcp
```

Or add only the server with `gemini mcp add --scope user --transport http pestopost https://pestopost.com/mcp`. Then start Gemini CLI and sign in with `/mcp auth pestopost`.

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "pestopost": {
      "url": "https://pestopost.com/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "pestopost": {
      "type": "http",
      "url": "https://pestopost.com/mcp"
    }
  }
}
```

### Hermes Agent

```sh
hermes plugins install PestoPost/mcp --no-enable
hermes plugins enable pestopost
```

Start a new session and sign in when your browser opens.

### Kimi Code

```sh
/plugins install https://github.com/PestoPost/mcp
```

### Rakazo

Open Integrations, choose **+**, then **From GitHub**, and paste `https://github.com/PestoPost/mcp`.

### Other apps

Add a remote (HTTP) server with the address `https://pestopost.com/mcp`.

## Try it

> Use Pestopost. Show me what needs me today, then plan three posts for next week in my brand voice and send them to me for approval.

> Show me what went live this week, with the links.

> Move Thursday's post to Friday morning.

## You stay in control

Each connected account has a mode that only you can change:

| Mode       | What happens                                                          |
| ---------- | --------------------------------------------------------------------- |
| Draft only | The assistant writes drafts. You schedule them.                       |
| Ask me     | The assistant plans posts, and each one waits for your approval.      |
| Autopilot  | Posts the assistant plans go out at their time. With Plus and Pro.    |

No tool can approve a post, send an answer to a comment, read private messages, connect an account or change a mode. You do that in Pestopost yourself.

## Before you install

- This repository holds settings and six skills, which are plain text. It runs no code on your computer and sends no usage data.
- Every tool call goes to `pestopost.com` and acts on your Pestopost account. The server decides which tools exist, so a version of this repository does not pin them.
- Posts go out publicly on the accounts you connected, following the mode you chose for each one.
- You sign in with OAuth in your browser. No key or password is kept in these files.

## What is in this repository

| File | Who reads it |
| --- | --- |
| `plugin.json`, `mcp.json` | Hermes Agent, Rakazo and other apps that follow [Agent Plugins](https://agent-plugins.org) |
| `.claude-plugin`, `.mcp.json` | Claude Code and Claude |
| `.cursor-plugin` | Cursor and Grok |
| `.codex-plugin` | Codex |
| `.antigravity-plugin`, `mcp_config.json` | Google Antigravity |
| `gemini-extension.json` | Gemini CLI |
| `kimi.plugin.json` | Kimi |
| `server.json` | The official MCP Registry |
| `skills` | Apps that read skills: six ready ways to work with Pestopost |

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

Write to [support@pestopost.com](mailto:support@pestopost.com). For a security problem, write to [security@pestopost.com](mailto:security@pestopost.com).

## License

The files in this repository are under the [MIT License](LICENSE). The Pestopost name and logo belong to Digital Socket, LLC and are not covered by it. The Pestopost service has its own [terms](https://pestopost.com/terms).
