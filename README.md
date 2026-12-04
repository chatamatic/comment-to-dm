# Comment-to-DM campaigns, set up by your AI

**Chatamatic** sends a private message with your link, freebie or discount code to everyone who
comments or messages a keyword on **Instagram, Facebook, Threads, LinkedIn and WhatsApp**:

> Comment **GUIDE** and I'll send you the free checklist 📋

Ask your AI assistant for the campaign in plain words. This repository gives it what it needs to
build it properly:

- **The `comment-to-dm` skill**: how to pick the channel and trigger, write a keyword that will not
  misfire, write the private message and the public reply (and keep the link out of the public one),
  check that the campaign can actually fire, and report on it afterwards.
- **The Chatamatic MCP server** at `https://mcp.chatamatic.io`: the tools that create, edit, switch on
  and pause campaigns and read leads and analytics in your Chatamatic workspace. Sign-in happens in
  the browser; there is no key to paste.

Works with any MCP client: chat apps that take custom connectors, coding agents, and editors.

## What you can ask

- "Send my free guide to everyone who comments GUIDE on my next Instagram reel."
- "Set up a Messenger reply: anyone who messages PRICE gets our price list."
- "When someone sends MENU to our WhatsApp, reply with the menu link."
- "Collect everyone who comments INTERESTED on our LinkedIn post as a lead."
- "Give a 20% code to people who comment CODE, until Sunday."
- "How did my campaigns do last week? Who still needs a reply?"
- "Pause the spring sale campaign."

## How it works

1. The assistant checks which workspace and social accounts are connected.
2. It proposes the keyword, the private message and the public reply, and creates the campaign as a
   draft.
3. For a comment campaign it finds the post with you and attaches it, or waits for your next post
   or reel and attaches itself when it goes out. DM-to-DM, story reply and WhatsApp campaigns need
   no post.
4. When the campaign can fire and you say yes, the assistant switches it on.
5. Everyone who uses the keyword gets the message once, through the platform's official API.

| Channel | Comment on a post | Direct message | What the person gets |
|---------|-------------------|----------------|----------------------|
| Instagram | ✓ posts and reels | ✓ DMs and story replies | a private message |
| Facebook | ✓ Page posts | ✓ Messenger | a private message |
| WhatsApp | | ✓ | a WhatsApp message |
| Threads | ✓ replies and mentions | | a public reply, or saved as a lead |
| LinkedIn | ✓ Page posts | | saved as a lead to contact |

Threads and LinkedIn do not let any app send private messages, so campaigns there reply in public or
collect leads.

## What the assistant can and cannot do

No tool sends a message or posts a reply itself, connects or disconnects accounts, changes your
plan or invites people. The assistant does not see what people wrote: for each lead it sees the
name and profile link the platform gives, the keyword that matched, and your notes.

It can switch campaigns on, and a live campaign answers real people automatically. So the skill
creates campaigns as drafts, and switches one on, pauses it or changes a live one only after you
agree. It acts with the role of the person who connected it, and plan limits apply exactly as in
the dashboard.

## Install

### Claude Code

```bash
claude plugin marketplace add chatamatic/comment-to-dm
claude plugin install chatamatic@chatamatic
```

The first time the assistant uses a Chatamatic tool, your browser opens: sign in, pick the
workspace, approve.

### Cursor

Install **Chatamatic** from the Cursor marketplace, or add the server to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "chatamatic": { "url": "https://mcp.chatamatic.io" } } }
```

### Chat apps (custom connector)

Add a custom connector with the address `https://mcp.chatamatic.io`, then sign in when the
Chatamatic page opens. To give the assistant the skill as well, upload the
[`skills/comment-to-dm`](skills/comment-to-dm) folder as a skill where your app supports skills.

### Any other agent

Copy [`skills/comment-to-dm`](skills/comment-to-dm) into your agent's skills folder and add the
MCP server `https://mcp.chatamatic.io` (streamable HTTP, OAuth). Agents without a browser can send
an API key from the Chatamatic dashboard in an `Authorization: Bearer` header.

## Account

Sign up at [app.chatamatic.io](https://app.chatamatic.io/signup). Every workspace starts on a free
plan with one active campaign; paid plans add more campaigns, WhatsApp and higher limits. Details:
[chatamatic.io](https://chatamatic.io/#pricing).

Documentation: [Connect an AI assistant](https://chatamatic.io/docs/ai-assistants/) ·
Privacy: [chatamatic.io/privacy](https://chatamatic.io/privacy/) ·
Contact: hello@chatamatic.io

## License

MIT
