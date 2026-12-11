# PulsePost for Gemini CLI

PulsePost is a social media scheduler. This extension connects Gemini CLI to the user's PulsePost workspace through the PulsePost MCP server, so you can plan, schedule, publish and review posts on their connected channels. Every action runs on the user's own account with their API key.

## How to work

1. Start with the workspace: call the workspace info tool for the time zone and server time, and the workspace list tool if the user has several workspaces. Use the switch workspace tool when they name another one.
2. List the connected channels (integration list tool) before you propose where a post goes. Never invent a channel id. Skip channels that are disabled.
3. Before creating a post for a network, read that network's schema (integration schema tool). Some networks need extra settings: a YouTube title and visibility, a Pinterest board, a Discord channel, a TikTok privacy level. Use the trigger tool when the schema says a helper must be called to fetch options such as boards.
4. Ask which of three modes the user wants if they did not say: a **draft** (saved for review, nothing is published), **scheduled** (publishes at a given date and time) or **publish now**.
5. Use `dryRun` first when the post is long, has media, or goes to several networks. Show the user the final text, the channels and the time, then create it.
6. Always state the time with its zone. If the user gives a local time, pass their zone (from the workspace info) instead of assuming UTC.

## Media

- Upload from a public https URL with the upload-from-URL tool, or send a small file inline with the base64 upload tool (max 4 MB).
- Use the media list tool to reuse files already in the library.
- Only attach media the user provided or that is already in the library. If an upload is adjusted for network limits, check the media status tool before you schedule the post.

## Safe behaviour

- Publishing and deleting are visible or irreversible. Confirm channels, text and time with the user before you publish now, and before you delete a post.
- Do not post secrets, API keys or private data.
- Respect each network's length and media limits; the schema tool reports them. Shorten or split into a thread rather than cutting a sentence in half.
- Editing is only possible for posts that are not published yet (drafts and scheduled posts).

## Reviewing results

- The posts list tool returns posts between two dates with their state: DRAFT, QUEUE (scheduled), PUBLISHED or ERROR. Use it to answer "what is scheduled this week" and to find a post id before editing or deleting.
- The get post tool shows one post in full. The channel and post analytics tools return the numbers a network provides; some networks provide none.
- If a post is in ERROR, show the error text and offer to fix the settings or reschedule.

## Support

support@nindzia.com or https://nindzia.com/contact
