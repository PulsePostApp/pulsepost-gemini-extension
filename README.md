# PulsePost for Gemini CLI

Schedule, publish and manage social media posts from [Gemini CLI](https://github.com/google-gemini/gemini-cli) with [PulsePost](https://nindzia.com).

This extension connects Gemini CLI to your PulsePost workspace through PulsePost's remote MCP server (Streamable HTTP). Ask Gemini to draft a post, schedule it on one or more channels, publish it right away, attach media, check what is scheduled this week, or delete a post. Everything runs on your own PulsePost account with your own API key.

PulsePost supports X, Threads, Bluesky, Mastodon, YouTube, TikTok, Instagram, Facebook, Pinterest, Tumblr, Telegram, Discord, Slack, Twitch, Kick, Lemmy, Nostr, DEV, LINE, Viber and more. Which channels you can post to depends on the accounts you connect in PulsePost.

## Install

```bash
gemini extensions install https://github.com/PulsePostApp/pulsepost-gemini-extension
```

Gemini CLI asks for two settings during install:

| Setting | Variable | Required | What it is |
|---|---|---|---|
| PulsePost API key | `PULSEPOST_API_KEY` | yes | Your key from PulsePost → Settings → Agents / Dev. Stored in your system keychain. |
| PulsePost base URL | `PULSEPOST_BASE_URL` | no | Leave empty for `https://nindzia.com`. Set it only if PulsePost support gave you a different server address (no trailing slash). |

Change them later with:

```bash
gemini extensions config pulsepost
```

You can also export the variables in your shell instead:

```bash
export PULSEPOST_API_KEY="your-key"
# optional
export PULSEPOST_BASE_URL="https://nindzia.com"
```

Restart Gemini CLI after changing settings. Run `/mcp` inside the CLI (or `gemini mcp list` in your shell) and check that `pulsepost` shows as connected.

## What you can ask

- "List my connected PulsePost channels."
- "Draft a post for X and Bluesky announcing our spring sale. Do not publish it."
- "Schedule this text on Mastodon for tomorrow 9:00 in my time zone."
- "What is scheduled for this week?"
- "Upload https://example.com/photo.jpg and attach it to a draft for Pinterest."
- "Delete the draft about the webinar."

## Tools

The MCP server exposes tools for channels and workspaces, per-network post schemas, creating drafts, scheduled and immediate posts (with a dry run), listing, reading, editing and deleting posts, media upload and library, free time slots, and channel and post analytics. The extension's `GEMINI.md` tells Gemini how to use them safely: confirm before publishing or deleting, read a network's schema before posting, state times with their time zone.

## Servers

The default server is `https://nindzia.com` (MCP endpoint `/api/mcp`). The endpoint is built from `PULSEPOST_BASE_URL`, so a workspace on another PulsePost server only needs that one setting. The API key is sent as `Authorization: Bearer <key>`.

## Privacy

The extension has no code of its own and runs nothing locally. It only registers the remote MCP server and a context file. Your prompts and post content go to PulsePost only when Gemini calls a PulsePost tool. See https://nindzia.com/privacy and https://nindzia.com/terms.

## Support

support@nindzia.com · https://nindzia.com/contact

## License

MIT. See [LICENSE](LICENSE).
