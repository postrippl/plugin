---
name: fix-failed
description: Find social media posts that failed to publish in Postrippl, explain why, and help fix them. Use when the user asks why a post didn't go out, says something failed, or wants to retry or repost failed posts.
---

# Fixing failed posts

The user's own instructions always come first. Nothing here posts anything without the user's yes.

## 1. Find them

Call `list_posts` with `filter: "failed"`, or use the post the user means. Then call `get_post` on each one: it gives the status and failure reason for every platform. A post can fail on one platform and publish on the others.

## 2. Explain each failure in plain words

Group by cause, and say which posts and platforms each cause affects.

| What the reason says | What it means | The fix |
|---|---|---|
| Expired, revoked or invalid token, sign-in, permission | The connection to that account broke | Reconnect the account on the Accounts page in Postrippl, then retry |
| Rate limit, too many requests, daily limit | The platform or plan limit was reached | Retry later; check `get_scheduling_limits` for a time with room |
| Caption too long, media size, format, duration, aspect ratio | The content doesn't fit the platform | Rewrite or change the media, then post again |
| Missing media, board or privacy setting | Something the platform requires wasn't set | Add it (see the `schedule` skill), then post again |
| Anything else | Unknown | Retry once; if it fails again, the user can contact Postrippl support with the post |

## 3. Fix it

- **Connection or temporary problems:** once the cause is fixed, the user can press Retry on the failed post in Postrippl's posts list. This keeps the same post.
- **Content problems:** offer a corrected post. Show the new caption, media and time, and after a yes, call `create_post` for only the accounts that failed. You can reuse the `mediaUrls` that `get_post` returned.

## 4. Don't lose anything

- Don't delete a post that published on some platforms. Deleting removes the post from Postrippl, not from the networks where it is already live.
- `delete_post` also removes the post's media files. If the new post reuses those `mediaUrls`, keep the old post until the new one has published, then let the user delete it in Postrippl.
- Ask before deleting anything.
