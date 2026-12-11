---
name: repurpose
description: Turn existing content into social media posts with Postrippl, such as a blog post, article, link, changelog, newsletter, transcript or video, with a version written for each platform. Use when the user wants to share, announce or promote something they already made.
---

# Repurposing content into posts

This skill turns one source into posts that fit each platform, then hands off to the `schedule` skill (one post) or the `plan-week` skill (a series). The user's own instructions always come first.

## 1. Read the source

- Use the text, file or link the user gave. If you can't open it, ask the user to paste the text. For a video, work from its title, description or a transcript the user provides; don't guess what is in it.
- Pull out the one main message, plus two to four supporting points, numbers or quotes that are actually in the source.
- Never add facts, prices, dates, quotes or claims that aren't in the source.

## 2. Check where it can go

Call `list_social_accounts`. Write only for platforms the user has connected, and ask which of them they want if they didn't say.

## 3. Write one version per platform

Write each version for how people read that platform. Don't paste one text everywhere.

- **X and Bluesky:** one sharp hook in a single post, within 280 or 300 characters. Each post must stand on its own; Postrippl doesn't post threads.
- **Threads:** conversational, a question or opinion works well, under 500 characters.
- **LinkedIn:** a short story or lesson. The first two lines must make people click "see more". Short paragraphs, up to 3,000 characters.
- **Facebook and Discord:** a plain announcement with the key point first.
- **Instagram:** needs an image or video. The caption carries the story, hashtags at the end. Links in captions aren't clickable, so don't rely on one.
- **Pinterest:** needs an image or video; a clear title and a description with searchable words.
- **TikTok and YouTube:** need a video. Only write for them if the user has one.

Add the source link where it helps (X, Bluesky, Threads, LinkedIn, Facebook, Discord) unless the user says not to.

## 4. Media

Ask whether the user has an image or video to attach. Prefer their own media; use an image from the source only if the user says they own it. Attach them as described in the `schedule` skill.

## 5. Show, then schedule

Show every version in one table (platform, caption, media) and let the user edit. Once they say yes:

- One moment for all platforms: one `create_post` with `caption` plus `platformCaptions` for each account.
- Several posts over days, for example a teaser, the launch and a follow-up: use the `plan-week` skill.
