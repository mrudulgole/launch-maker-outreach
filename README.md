<p align="center">
  <img src="assets/banner.png" alt="launch-maker-outreach: a Claude skill for team Product Hunt launch outreach" width="100%">
</p>

# launch-maker-outreach

A Claude skill that turns a Product Hunt launch into a team sport. Each teammate runs a prompt in their own Claude, from their own LinkedIn and X. It works through recent Product Hunt leaderboards one product at a time, writes each maker a short note about their launch, and logs every person in one shared Notion tracker so nobody hears from your team twice.

## Background

This is the structure behind our Product Hunt launches. It took CreateOS to #1 Product of the Day. For CreateOS Sandbox OSS, fourteen of us ran it across more than a hundred past leaderboard days and finished #3 for the day, and our other launches with it have landed at or above #3. Everything we got wrong along the way is written into the skill as a rule, so you start where we finished.

## What it does

- **Splits the work.** Past leaderboard days are divided across your team, each person with their own dates, prompt page and progress row.
- **Finds the right people.** It opens each launch's team list, contacts makers, skips hunters, and verifies every profile before sending.
- **Writes notes people answer.** Each note opens with their launch and one real detail about their product, then makes one clear ask. The wording changes on its own before launch, on launch day and after.
- **Respects limits.** It reads each person's LinkedIn plan, keeps to safe daily and weekly caps, uses free channels first, and falls back to X.
- **Keeps one record.** A shared Notion log shows who was contacted, on which channel, with what message, live as the team works.
- **Handles the messy middle.** It covers short fixes you paste into chats that are already running, a retry pass for people still waiting, and a launch-day push when you are close to the top.

## How it works

| Phase | What happens |
|---|---|
| 1. Intake | One batch of questions: product facts, launch link, launch time, the ask for each phase, team roster, leaderboard range, sending mode. |
| 2. Tracker | Two Notion databases (days and people) with personal views for every teammate. |
| 3. Dates | Contiguous blocks of leaderboard days per person, no overlaps. |
| 4. Prompts | One prompt page per person, a Slack DM with each link, and a team announcement. |
| 5. Live ops | Paste-in fixes, extra days, a retry pass and the launch-day push. |
| 6. Wrap-up | Totals, acceptance and reply sampling, and a debrief. |

## What you need

- Claude with browser control: Cowork with Claude in Chrome, or Claude Code with a browser tool.
- The Notion connector (Google Sheets or CSV also work as the tracker).
- Slack, if you want Claude to send the team DMs and the announcement.
- Each teammate signed in to LinkedIn, Product Hunt, X and Notion in their own Chrome.

## Install

**Claude Code**

```
/plugin marketplace add mrudulgole/launch-maker-outreach
/plugin install launch-maker-outreach@launch-maker-outreach
```

**As a plain skill folder**

```
git clone https://github.com/mrudulgole/launch-maker-outreach.git
cp -r launch-maker-outreach/skills/launch-maker-outreach ~/.claude/skills/
```

**Claude apps (Cowork, claude.ai)**

Download `launch-maker-outreach.zip` from the [latest release](https://github.com/mrudulgole/launch-maker-outreach/releases/latest) and upload it in Claude's skills settings.

## Use it

Start a chat and say what you are launching, for example:

> We launch on Product Hunt next Tuesday. Set up maker outreach for our team of eight.

Claude asks the intake questions, builds the tracker, assigns dates, writes each person's prompt and, once you approve, sends the DMs. During the launch, ask it for a retry pass or a launch-day push.

## Rules it follows

A few of the lessons the skill enforces:

- Anyone labelled Hunter on a launch is skipped, even if they are also a maker.
- One product at a time: find, verify, write, send and log before opening the next.
- Link to the launch itself, never the product page, which can show older launches with similar names.
- Click only inside a person's own LinkedIn profile header. Sidebar Connect buttons send to someone else.
- Failed X messages never stop a run.
- Read Notion through saved views only, so a whole team's agents do not exhaust the query allowance.
- Track accepted and replied from day one, or you cannot tell which notes worked.

## Before you run it

This skill sends messages from your own accounts. LinkedIn and X limit automated and bulk messaging, and Product Hunt has its own community guidelines on asking for votes. Read them, keep the default caps, start with approve-each-batch mode, and stop the moment a platform shows a warning. You are responsible for how it is used on your accounts.

## License

[MIT](LICENSE)
