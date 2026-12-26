---
name: schedule
description: Schedule, publish or draft social media posts with Postrippl (Instagram, TikTok, X, YouTube, LinkedIn, Facebook, Threads, Pinterest, Bluesky, Discord). Use when the user wants to post, schedule, plan or draft content for social media, attach local images or videos to a post, or check, list, edit, move or delete posts they scheduled.
---

# Scheduling posts with Postrippl

Postrippl publishes to the social accounts the user connected in Postrippl. You reach it through the Postrippl tools that come with this plugin.

## If the tools are missing or ask for sign-in

The first call opens a browser sign-in. If the Postrippl tools are not available or say the user is not signed in, ask the user to connect Postrippl and sign in with their Postrippl account.

## Order of calls

1. `list_social_accounts`: the `id` of each account is what `accountIds` takes. If the list is empty, ask the user to connect one on the Accounts page in Postrippl, and stop.
2. `get_scheduling_limits`: checks the plan and how many posts each platform can still take around the target time. Call it before posting.
3. `create_post` for one post (to one or several accounts), or `create_bulk_posts` for a series (up to 20, all scheduled, all or nothing). Pass a `batchKey` to `create_bulk_posts` so a retry never duplicates the batch. For a series, follow the `plan-week` skill.
4. `get_post` or `list_posts` to check what happened. `delete_post` removes a post; it does not delete one that is already live on the network.
5. `update_post` to move or rewrite a post that hasn't gone out yet: send only what changes. `mediaUrls` is the full new list, so include the files to keep. An account with its own caption keeps it unless `platformCaptions` changes it. Don't delete a post and create it again to change it.

## Before you post

- Show the user the exact text, accounts, media and time, and get a yes. Do the same before changing a post. Posting is public and can't be taken back. If they haven't said when, ask, or offer a draft (`isDraft: true`).
- Times are ISO 8601 with an offset, in the user's timezone unless they say otherwise: `2026-05-04T09:00:00+02:00`. Use `postNow: true` only when they ask to post right away.
- Some connections are drafts only. If a result says the post was saved as a draft, tell the user they schedule it in Postrippl.

## Writing for each platform

Write a caption that fits each platform rather than one text everywhere. Put the shared caption in `caption` and per-account versions in `platformCaptions`, one entry per account id.

| Platform | Caption limit | Notes |
|---|---|---|
| X | 280 (4,000 with Premium) | Short, one idea. No hashtag stacks. |
| Bluesky | 300 | Like X. |
| Threads | 500 | Conversational. |
| Pinterest | 800 | Needs an image or video and `pinterestBoardId`; ask the user for the board. |
| Discord | 2,000 | Plain text, Markdown works. |
| Instagram | 2,200 | Needs an image or video. Hashtags at the end. |
| TikTok | 2,200 | Needs a video, or images (sent as a photo carousel), and `tiktokPrivacy`: ask the user who can see it, never pick for them. Or `tiktokDrafts: true` to send it to their TikTok drafts. |
| LinkedIn | 3,000 | First two lines carry it; line breaks help. |
| YouTube | 5,000 | Needs a video. The first line becomes the title (100 characters max). |
| Facebook | 63,206 | |

## Media

A post takes up to 4 images, or 1 video. Never mix them.

- **Public URL:** pass it in `mediaUrls`.
- **A file attached in the chat:** if you have the `attach_files` tool, call it with that file, then pass the `mediaUrl` it returns.
- **Local file** (anything on the user's disk):
  1. Get each file's size in bytes and MIME type (`image/jpeg`, `image/png`, `video/mp4`, ...).
  2. Call `request_media_upload` with a `files` list giving each file's name, type and size.
  3. Upload each file's raw bytes with an HTTP PUT to the returned `uploadUrl`. The `Content-Type` header must equal the `type` you sent. Don't use form-data or base64. Upload URLs expire after 10 minutes; request new ones if needed.
  4. Pass the returned `mediaUrl` values in `mediaUrls`.

## When something fails

- A limit error: read `get_scheduling_limits` again and suggest another time or fewer accounts.
- No plan: the tool's answer says what is missing. Pass that on, and stop.
- A post shows `failed`: `get_post` gives the reason per platform. Reconnecting the account on the Accounts page in Postrippl fixes most sign-in errors.
