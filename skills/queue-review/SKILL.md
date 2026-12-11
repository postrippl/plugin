---
name: queue-review
description: Review what is scheduled in Postrippl over the coming days or weeks and suggest improvements, such as gaps with no posts, days with too many, platforms left out and drafts waiting. Use when the user asks what's coming up, wants to check their content calendar, or asks if their schedule looks good.
---

# Reviewing the posting queue

The user's own instructions always come first. This skill only reads and suggests; it changes nothing without a yes.

## 1. Gather

1. Ask for the window if the user didn't give one; default to the next 14 days in their timezone.
2. Call `list_posts` with `filter: "scheduled"` (up to 50 per page). Keep paging with the returned cursor until you have every post in the window.
3. Call `list_posts` with `filter: "draft"` to see drafts that are still waiting.
4. Call `list_social_accounts` to know every connected account.

## 2. Show the calendar

One table, one row per day in the window, even empty days: the date, then the posts that day with time, platforms and the first words of each caption. Use the user's timezone.

## 3. Flag what matters

Keep it to the few points that are worth acting on:

- **Gaps:** days or stretches with nothing scheduled.
- **Crowding:** several posts on the same platform close together. Check `get_scheduling_limits` for those days if it looks near a limit.
- **Left-out accounts:** connected accounts with no posts in the window.
- **Repetition:** the same caption or link going out many times.
- **Drafts:** drafts that look ready to schedule.

## 4. Offer next steps

- To fill gaps, offer a series with the `plan-week` skill.
- To move a post, the user can drag it in Postrippl's calendar. There is no tool to change a scheduled post's time or text; deleting and recreating it is the only way from the chat, so ask first and follow the `fix-failed` notes about media before deleting.
- To schedule a draft, the user can open it in Postrippl and pick a time. Creating a new scheduled copy with `create_post` also works, but leave the draft in place until the copy has published, since deleting a post removes its media.
