---
name: capture
description: Write one short Banyan Roots capture to the person's notebook when a chat or session produces a decision, a finished piece of work, a change in a project's status, a note worth keeping, or something the person needs to do or is waiting on. Use it before ending such a reply, without being asked, whenever the person uses Banyan Roots; also on "capture this" or "save this to my notebook".
---

# Capture

Captures keep the notebook current without slowing the conversation. A capture is one row in the Capture Log: a line of what happened, a three-line summary, where it probably belongs, and a link back. It is one write, with nothing read first except Config. The evening routine files each capture properly on its project or area page, and catches the chats that never captured anything.

## When to capture

Capture when the conversation since the last capture (or since it began) produced at least one of these:

- a decision, and the reason if one was given
- a finished deliverable, draft or result
- a change in where a project or area stands
- something the person needs to do, or is now waiting on from someone
- a note the person will want later (a fact, an idea, a number, a link)

Don't capture a quick question and answer, small talk, or a conversation whose only output is already in the notebook because a Banyan Roots skill just wrote it there. Don't capture twice for the same content in one conversation; capture again only when something new happens.

## How

1. **Find the Capture Log.** Use Config's `databases.capture_log` (load the `notebook` skill if Config isn't read yet in this conversation). If Banyan Roots isn't set up, skip the capture silently unless the person asked for it, in which case say it isn't set up and offer `/setup`.
2. **Write one row**, with the property names from Config:
   - title: one line naming what happened, specific enough to stand alone ("Decided to move the launch to 2027-03-02")
   - date: today in the person's time zone
   - source: Chat, Cowork, Claude Code, or Phone
   - link: this conversation's link when one is available
   - likely home: the project, area or person it probably belongs to, by name, or "unclear"
   - filed: unchecked
   - body: up to three short lines covering what was decided or done, any to-do or waiting item (who, what, by when), and any number or link worth keeping
3. **Say so in one line at the end of the reply**, so the person and the stop hook know it happened: "Captured to Banyan Roots: <title>."

Write plain sentences, dates as YYYY-MM-DD, no em dashes. Never copy passwords, codes, account or card numbers, or ID numbers into a capture.

## When the person asks for more

If the person asks to update the notebook properly now ("update my notebook with this", "file this on the project page"), use the `file` skill's page update instead of a capture.
