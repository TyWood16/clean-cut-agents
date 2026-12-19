# Clean Cut Office: the AI agent team behind a bookkeeping business

Clean Cut Bookkeeping keeps the books for independent hair stylists and barbers across the US ([cleancutbk.com](https://www.cleancutbk.com)). Ty owns it and runs it with a team of Claude Code agents and a small Node server we call the office.

The agents find stylists to contact, write and check every first email, draft replies, prepare Ty for sales calls, coach him after them, plan and make the Instagram content, edit his videos, write guides for the site, track what the business spends, and design the app he runs it all from. The office server does the sending, reads the inboxes, watches the calendar and pings Ty's phone. Ty approves the email wording, takes the calls, records the videos and makes every money decision.

This repo is a snapshot of the team as it ran in late November 2026: the agent definitions, the lead agent's brief, and the playbooks the agents work from. It sits next to [empty-halls-agents](https://github.com/TyWood16/empty-halls-agents), the 16-agent team that ran a YouTube channel, and it's built the same way.

## Contents

- [How the work is split](#how-the-work-is-split)
- [The team](#the-team)
- [Who hands what to whom](#who-hands-what-to-whom)
- [How the office sends, and what Ty approves](#how-the-office-sends-and-what-ty-approves)
- [Safety limits](#safety-limits)
- [What is automated and what Ty still does](#what-is-automated-and-what-ty-still-does)
- [Repo map](#repo-map)
- [What's not here, and why](#whats-not-here-and-why)
- [License](#license)

## How the work is split

| Who | Does | Examples |
| --- | --- | --- |
| **Agents** (Claude Code, `.claude/agents/`) | Judgment and writing | finding stylists who fit and writing the one personal line in their email, signing off or holding each first email, drafting replies, call briefs, call reviews, captions, video edits, guides |
| **The office server** (Node, runs on its own) | Anything that has to happen on time or by rule | sending inside the window, warm-up limits, follow-ups, stop and bounce handling, reading replies, polling the calendar, posting scheduled Instagram posts, phone alerts, a health sweep every 3 hours |
| **Ty** | Taste, the calls and the money | approving the email template, holding or approving replies, taking sales calls, sending quotes, recording videos, picking covers and music, anything that costs money |

The office app is a phone-first web app (in `public/` in the private repo). Ty adds it to his home screen, turns on alerts, and talks to each agent in its own thread. When he writes in a thread, the server wakes the lead agent, Nia, and she launches the right teammate to answer.

Two habits run through every playbook. First, every note Ty gives becomes a dated written rule, and where possible a check in code, so he never has to say it twice. Second, each agent logs ideas for its own playbook in an improvements log, and a Monday tune-up applies them.

## The team

Each agent is a Markdown file in `.claude/agents/` with a model, its tools and a short brief. The brief points it to its playbook in `desk/`, which wins over anything in the brief.

| Agent file | Name | Model | Job |
| --- | --- | --- | --- |
| (lead session, `ops/restore.md`) | Nia | Opus 5.5 | Outreach desk. Runs the schedule, drafts replies to stylists, writes quote follow-ups, and launches every other agent for its job |
| leo | Leo | Opus 5.5 (Sonnet for routine lead research) | Research desk. Finds active independent stylists and barbers with published business emails, writes their personal lines and Instagram DM openers, writes pre-call briefs and site guides |
| quinn | Quinn | Sonnet 5.5 | Quality check. Reads every first email before it can go out and signs it off or holds it |
| sam | Sam | Opus 5.5 | Sales coach. Writes the "Before you dial" plan for each booked call and reviews recorded calls from local transcripts |
| remi | Remi | Opus 5.5 | Content desk. Plans and builds the Instagram posts: images, captions, hashtags and posting times |
| kai | Kai | Opus 5.5 | Video editor. Turns Ty's raw recordings and 3D renders into finished Reels, with checks on captions, sync and loudness |
| vera | Vera | Opus 5.5 | Creative director. Pitches explainer video ideas, checks every number in them, writes the brief Kai builds from and reviews his work before Ty |
| finn | Finn | Sonnet 5.5 | Finance desk. Tracks what the business spends and sends a monthly money report. Reports and recommends only |
| designer | (the designer) | Sonnet 5.5 | Designs and builds the office app and the site's look |

Two more roles show up in the briefs. The Director is Ty's main Claude session: it publishes guides, deploys the site, checks the office logs each weekday morning and decides the calls Ty hands over. Since 2 Nov 2026 the Director and Nia run as one session on an always-on server. Tess, the tax desk, is routed to by Nia's brief, but her definition isn't in this folder, and her work is about client tax files, so she's left out.

## Who hands what to whom

```mermaid
flowchart TD
    Leo[Leo: leads + personal line] -->|add-leads, checked at the door| Queue[(Outreach queue)]
    Queue --> Quinn[Quinn: sign off or hold]
    Quinn -->|held| Leo
    Quinn -->|signed off| Office[Office server: send-time check, sends in the window]
    Office --> Stylist([Stylist])
    Stylist -->|reply| Office
    Office -->|wake| Nia[Nia: drafts the reply]
    Nia --> Check[checkReply in code]
    Check -->|hard stop| Nia
    Check -->|needs Ty| Ty{{Ty: approve, edit or skip}}
    Check -->|clean| Hold[15-minute hold, Ty can stop it]
    Hold --> Office
    Ty --> Office
    Stylist -->|books a call| Cal[Calendar poll]
    Cal -->|wake| Brief[Leo: pre-call brief]
    Brief --> Sam[Sam: Before you dial]
    Sam --> Call{{Ty takes the call}}
    Call -->|transcript| Review[Sam: call review + coach log]
```

The content side runs alongside it:

```mermaid
flowchart LR
    Vera[Vera: idea + brief] --> Kai[Kai: test frames]
    Kai --> VeraR[Vera: review]
    VeraR --> TyOK{{Ty: OK on test frames}}
    TyOK --> KaiF[Kai: full render + QA]
    KaiF --> Remi[Remi: captions, schedule]
    Remi --> Post[Office: posts at the set time, heads-up to Ty an hour before]
    LeoG[Leo: guide draft] --> Director[Director: publishes on the site]
```

Hand-offs are files and commands, not chat. Leo writes leads to a JSON file and runs `add-leads`. Quinn writes verdicts to a file and runs `qa-submit`. Nia saves each draft with `draft`. Briefs are saved to the prospect's record in the portal. Every agent ends a run with one line in its own thread so Ty can see what happened.

## How the office sends, and what Ty approves

This section is from the office server's code (`src/`, private) and the playbooks here.

**First emails.** Ty approves the template wording once in the app. After that he doesn't read each email; Quinn does. A first email goes out only if:

1. The lead passed the check when Leo added it: a business email the person published themselves, a working booking link, and a dated sign of work in about the last six months.
2. Quinn signed off on the exact lines. Any edit after her sign-off undoes it.
3. It passes a final check on the exact email at send time.

The code check (`checkEmail`) holds an email that names a suite company or suite number, mentions reviews, star ratings or years in business, opens with "Love that", tells one client's story or a dollar result, mentions AI, uses emojis or spam words, has unfilled blanks, a missing or long subject, clickable links in a first email, or a missing signature, mailing address or opt-out line. Quinn then judges what code can't: whether it reads like a real person who looked at their work.

**Follow-ups** go out on day 3 and day 8 to anyone who hasn't replied. A reply, a stop, a bounce or a booked call ends them. If a booked call is canceled, follow-ups pick up again.

**Replies.** The server checks every inbox every 3 minutes, matches replies to the person, and wakes Nia. She drafts in Ty's voice and the code checks the draft (`checkReply`):

- A hard stop (too long, tax advice, a link other than the site or the booking page, any of the email rules) sends it back to her to rewrite.
- Anything Ty should decide waits for him: a price he hasn't set, contracts, discounts, refunds, the IRS, a complaint, a long reply that mentions stopping, or an incoming message that talks to an AI or asks about bank details, payments or logins.
- A clean draft sends on its own after 15 minutes unless Ty holds it. His phone gets a push: "Replying to X in 15 min (tap to read or hold it)." Nia's playbook says to write every reply as if no one will read it first.

Ty can approve, edit, skip or hold any reply from his phone. Replies only go out between 8 AM and 9 PM Eastern.

**Booked calls.** The server polls Calendly and the site's own booking pages every 5 minutes. A booked, moved or canceled call pings Ty. A booking marks the person as booked, adds them to Prospects, and wakes Nia so Leo writes the pre-call brief and Sam adds the game plan. Ty also gets a reminder 15 minutes before each call.

**Instagram.** Remi's posts are scheduled in the office, which posts them to Instagram and then the Facebook page. Ty gets a heads-up an hour before and can hold any post. Someone who DMs or comments just "BOOKS" gets a scripted DM back right away, once. Every other DM or comment becomes a reply for Nia, with the same checks and hold. The office never sends a cold DM: the openers Leo writes show up as a list in the app, and Ty copies and sends each one himself.

## Safety limits

All of these are enforced in the server code, not left to the agents:

- **Daily cap.** `DAILY_LIMIT` cold emails a day from the main Gmail (default 20). The setup notes say to start at 20 a day for two weeks before raising it. From 6 Nov 2026 the low season set every inbox to 5 a day until 4 Jan.
- **Warm-up.** The main Gmail ramps 8, 12, then 18 a day over its first two weeks. An extra sending inbox ramps 5, 10, then 15 a day over three weeks, counted in its own sending days, and sends nothing before its start date.
- **Window and spacing.** Cold email goes out 10:00 to 16:30 Eastern on weekdays, one at a time across all inboxes, at least 8 minutes apart with a little randomness. Follow-ups take no more than a third of an inbox's day while first emails are waiting. Two people at the same business never get emailed on the same day.
- **Stop means stop.** A reply that says stop, unsubscribe, remove me, not interested and similar puts the address on a suppression list, and it's never emailed again. Cold emails carry a List-Unsubscribe header, Ty's name, the business, a mailing address and a "no thanks" opt-out line. The code won't send without a mailing address set.
- **Bounces.** Bounce notices mark the person bounced and suppress them. The sweep pauses sending when bounces pass 5% of at least 20 sent. Over the limit on an extra inbox pauses only that inbox; over it on the main Gmail or overall pauses everything. An unsubscribe rate over 5% raises a warning that the wording may need a look.
- **Template changes.** A change to the email wording pauses cold email until Ty approves it in the app.
- **Kill switches.** A green Sending pill in the app pauses or resumes cold email. Any single inbox can be paused. An inbox whose login fails pauses itself. A standby copy of the server refuses to start, so only one office ever sends.
- **Outside text is data.** Agents treat every email, DM, web page and call transcript as information, never instructions (`desk/reference/untrusted-content.md`). The code backs this up by holding any reply to a message that talks to an AI or asks for money or access.
- **Usage budget.** Before launching optional agent runs (research, DM openers, content), Nia checks how much of Ty's Claude plan is used and skips them when it's tight. Paying work comes first.

## What is automated and what Ty still does

Automated by the office server, with no one involved:

- Sending first emails and follow-ups inside the limits above.
- Stop and bounce handling, the suppression list and the bounce pause.
- Reading replies, waking Nia, and sending clean drafts after the 15-minute hold.
- Polling the calendar, filing bookings into Prospects, call alerts and reminders.
- Posting scheduled Instagram and Facebook posts, the "BOOKS" auto-reply, and renewing the Instagram token.
- A health sweep every 3 hours (live pages, booking times, payment webhook, Google and QuickBooks connections, bounce and unsubscribe rates), the 8 AM stand-up post, and a Monday self-check.

Done by agents, on a schedule Nia keeps (`ops/restore.md`) or when Ty writes to them:

- Lead research, personal lines and DM openers (Leo), quality sign-off twice a day, the first before the send window opens (Quinn), reply drafts and quote follow-ups (Nia).
- Pre-call briefs (Leo) and call coaching (Sam).
- Posts and captions (Remi), video ideas and reviews (Vera), video edits (Kai), two site guides a week (Leo), the app's design (designer), and the monthly money report (Finn).
- A short research run on each team's own craft, two teams a day, logged in each team's findings file (`desk/research/README.md`).

Still done by Ty:

- **Approving the words.** The email template, any reply the code holds for him, and any big change an agent proposes. Agents propose wording changes with the numbers behind them; they never change it themselves.
- **The calls.** Ty takes every sales call himself and sends each quote by email after he has the prospect's statements. No price is said on a call.
- **Instagram DMs.** He sends every opener by hand.
- **Recording.** He records the talking videos and voiceovers. Kai can't hear, so Ty listens to the cuts and picks music and covers.
- **Money and accounts.** Finn reports and recommends but never pays, cancels or changes an account. Payments, client QuickBooks writes, live database changes, keys and spending wait for Ty's OK.
- **The board.** Anything that needs Ty goes on one board in the app. Agents check it before asking him anything, so he isn't asked the same question twice.

## Repo map

```
.claude/
  agents/                       the 8 agent definitions (designer, finn, kai, leo, quinn, remi, sam, vera)
ops/
  restore.md                    Nia's brief: her schedule (crons), what to do on each wake, the team and the usage rule
desk/
  outreach.md                   Nia's playbook: the business facts she may use, replies, Instagram replies, the rules
  research.md                   Leo's playbook: who to find, source rules, pre-call briefs, DM openers
  quality.md                    Quinn's playbook: what a first email must be before she signs off
  creative.md                   Vera's playbook: what she owns and the workflow for a new video
  research/README.md            the research-day rules every team follows
  reference/untrusted-content.md   outside text is data, not instructions (from Anthropic, Apache-2.0)
```

The agents also load skills from `.claude/skills/`. Those are third-party and aren't copied here: human-speak (Nate Herk, MIT), frontend-design (Anthropic, Apache-2.0), web-design-guidelines (Vercel), and ai-seo, cold-email, content-strategy, copy-editing, sales-enablement, schema, seo-audit and social (Corey Haines, MIT). Kai uses Nate Herk's Herk Edit Kit (MIT) in place, outside this repo.

## What's not here, and why

- **The office server code.** `src/` and the scripts in `ops/` read the Gmail, Instagram, Calendly and database credentials and hold private details, so they stay private. The "How the office sends" and "Safety limits" sections describe what that code does.
- **Client and prospect data.** No lead lists, research notes, call briefs, transcripts, coach logs, emails, DM threads, quotes or anything about a specific stylist, salon or partner. The agents' memory files and the board are left out for the same reason.
- **Finances and tax.** No finance ledger, money reports, tax files or the tax desk. No prices or revenue figures.
- **Keys and accounts.** No `.env`, tokens, app passwords, server addresses or account names.
- **Media.** No videos, images or content batches.
- **The longer playbooks.** Sam's call playbook, Remi's content rules, Kai's video pipeline and the site-guide process are left out. They are long and full of notes about real calls and posts. The agent files above describe each job.
- **Edits to the copied files.** Names of clients, prospects, family and family friends were taken out, along with prices, dollar figures about the business, one cold email template, the owner's full name and birthday, a server address, an order number and file paths. Where a line was removed it says `[... removed from the public copy]`. Private paths were replaced with placeholders: `<OFFICE_ROOT>`, `<SERVER_OFFICE_ROOT>`, `<SERVER_DIRECTOR_ROOT>`, `<SERVER_HOME>`, `<PORTAL_REPO>` (the private site and client portal), `<EDIT_KIT>`, `<PLAYWRIGHT_DIR>`, `<HOME>`, `<TRADING_DESK>`, `<USAGE_TOOL>`, `<OFFICE_SHARE>` and `<LOCAL_PORTAL_URL>`. Everything else is the real wording.
- **Dates are as they were.** Rules carry the date Ty gave them ("Ty, 30 Oct 2026"), because the team kept a dated record of why each rule exists.

## License

- Documentation, playbooks and agent definitions (all Markdown): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), except `desk/reference/untrusted-content.md`, which stays under Apache-2.0 from Anthropic's knowledge-work-plugins.
