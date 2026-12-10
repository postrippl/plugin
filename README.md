# Postrippl

Schedule and publish social media posts from Claude. [Postrippl](https://postrippl.com) posts to Instagram, TikTok, X, YouTube, LinkedIn, Facebook, Threads, Pinterest, Bluesky and Discord.

This plugin adds:

- **The Postrippl connection** to `https://postrippl.com/api/mcp`. You sign in with your Postrippl account in the browser the first time Claude uses it. There is nothing to copy or paste.
- **A `schedule` skill** that teaches Claude how to check your connected accounts and plan limits, write a caption that fits each platform, attach images and videos from your computer, and schedule, publish or save posts as drafts.

You need a Postrippl account with at least one connected social account. Connect accounts at [postrippl.com](https://postrippl.com).

## What you can ask

- "Schedule this for tomorrow at 9am on X and LinkedIn: ..."
- "Post the launch screenshot to Instagram with a caption about the new calendar."
- "Plan a week of LinkedIn posts about our spring menu, one a day at 8am."

Claude shows you the text, accounts, media and time before anything is posted, and asks you to confirm.

## Data and privacy

- Postrippl receives what you ask Claude to post: captions, times, the accounts to post to, and media links. It returns your connected accounts (platform, username, profile link) and your posts.
- When you attach a file from your computer, Claude uploads it with an HTTP PUT to a short-lived signed address that Postrippl returns. That address points to Postrippl's media storage on Cloudflare R2. Files never attached to a post are deleted after 24 hours.
- Nothing else is downloaded or run. Posts and media are kept while your Postrippl account is open. See the [privacy policy](https://postrippl.com/privacy-policy) and [terms](https://postrippl.com/tos).

## Support

Guide: [Postrippl for Claude](https://postrippl.com/guides/claude). Questions: [support@postrippl.com](mailto:support@postrippl.com).

## License

MIT
