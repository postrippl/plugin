# Postrippl for Hermes Agent

Schedule and publish social media posts from Hermes. [Postrippl](https://postrippl.com) posts to Instagram, TikTok, X, YouTube, LinkedIn, Facebook, Threads, Pinterest, Bluesky and Discord.

Postrippl is a paid service operated by DORIAN BAFFIER TECH PTE. LTD., a company registered in Singapore, which also publishes this plugin.

## Install

```sh
hermes plugins install postrippl/plugin/hermes --enable
hermes mcp login postrippl
```

You need Hermes 1.0.0 or newer. The second command opens Postrippl in your browser, where you sign in and approve access. There is no API key to copy.

You need a Postrippl account with a plan and at least one connected social account.

## What it adds

- **The Postrippl MCP server**, hosted at `https://postrippl.com/api/mcp`.
- **Three skills**: `schedule` (write, schedule, publish and edit posts), `plan-week` (a series of posts from one brief) and `get-started` (check your accounts and write a first post).

## What you can ask

- "Schedule this with Postrippl for tomorrow at 9am on X and LinkedIn: ..."
- "Plan a week of LinkedIn posts in Postrippl about our spring menu, one a day at 8am."
- "Move tomorrow's Postrippl post to Friday at 10am."
- "My TikTok post failed in Postrippl. Try it again."

The skills are written for requests that name Postrippl or continue a Postrippl task, not for general requests to write posts.

## What to know before you install

- **It can post in public.** The tools publish, schedule, edit and delete posts on the real accounts you connected in Postrippl. The skills tell Hermes to show you the text, accounts, media and time and to wait for your yes.
- **The server is marked `untrusted`**, so Hermes asks you before each Postrippl tool call.
- **Network:** Hermes talks to `postrippl.com`. When you attach a file from your computer, the skill has Hermes read that file and upload it to a short-lived signed address on Postrippl's media storage (Cloudflare R2). Files never attached to a post are deleted after 24 hours.
- **What Postrippl receives:** captions, times, the accounts to post to and the media you attach. It returns your connected accounts and your posts.
- **Sign-in:** OAuth in the browser. Hermes stores the tokens. This plugin holds no password, key or token.
- **The tool list lives on the server**, so it can change without a new version of this plugin.
- **No code, hooks or telemetry** in this plugin: it is two JSON files and three skills. It doesn't update itself.

See the [privacy policy](https://postrippl.com/privacy-policy) and [terms](https://postrippl.com/tos).

## Support

Guide: [Postrippl for Hermes Agent](https://postrippl.com/guides/hermes-agent). Questions: [support@postrippl.com](mailto:support@postrippl.com).

## License

MIT
