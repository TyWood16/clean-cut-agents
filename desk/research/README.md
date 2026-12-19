# Research days

Ty, 30 Oct 2026: "We need to be on top of things every day and never satisfied. Everyone has their own md and folder of information that they store and can make decisions based off of their findings." Every team researches its own craft on a schedule, saves what it finds in its own folder, and uses it to get a little better each week. The work has to fit inside Ty's Claude plan.

## Who researches what

| Team | Who | Folder | What they dig into |
|---|---|---|---|
| Sales | Sam | `sales/` | Discovery questions, objection handling, closing, follow-up timing, pricing talk for small service businesses. Feeds desk/sales-coach.md. |
| Design | designer | `design/` | UX for people booking a service on their phone: landing pages, booking flow, trust signals, pricing pages, forms, speed, other bookkeepers' sites. Feeds the site and the office app. |
| Content | Remi | `content/` | What's working on Instagram and Facebook for beauty pros and small-business money accounts: formats, hooks, hashtags, carousels vs Reels, post times, the grid, platform rule changes. Feeds desk/content.md. |
| Video | Kai | `video/` | Short-form video that holds attention: the first 3 seconds, length, captions, pacing, editing styles, cover frames, what top accounts in our niche do. Feeds desk/video.md. |
| Guides | Leo | `guides/` | What stylists and barbers search for, keyword gaps, what ranks and why, competitor guides, Google search changes. Feeds desk/guides.md. |
| Skills | Leo | `skills/` | New and better Claude Code skills for every team, vetted with the checklist in skills/shortlist-*.md before anything is installed. Saturdays. Ty, 31 Oct 2026: "we are in this for the long haul, we need the best skills possible." |
| Outreach | Nia | `outreach/` | Cold email deliverability and reply rates, subject lines, Gmail/Yahoo sender rules, Instagram DM limits, partner outreach. Feeds desk/outreach.md. |

## The schedule (rotation.json)

Two teams on weekdays and two on Saturday, so each team gets 2 runs a week. Nia's session starts them at 11:23 AM ET (DAILY RESEARCH in ops/restore.md), and the stand-up lists who researches today.

## Usage rules
- Before each run: `node <USAGE_TOOL>`. If it exits 1 (ahead of weekly pace) or the 5-hour window is at 80% or more, skip the run. Paying work comes first.
- Use Sonnet for every research run. Opus is only for building something a finding led to, and the Director decides that.
- One question per run. At most about 12 searches or page reads. Stop when the question is answered.
- Read your own findings.md first so you never research the same thing twice.

## How to write a run up
Add one entry to the top of your findings.md, under "Log", in this shape:

```
## 2026-10-31: <the question, in plain words>
**Found:** 2 to 5 short bullets. Each ends with its source and how strong it is: (data), (platform rule), (expert opinion) or (vendor claim, they sell this).
**For us:** what it means for Clean Cut, in 1 or 2 sentences.
**Proposal:** one of
- Small change: a reversible change inside your own lane that follows every rule (a hashtag set, a playbook line, a caption habit). Make it, then say where.
- Big change: anything Ty would notice, anything on the live site, any price or offer, anything that costs money. Write it up as a proposal (a mockup in your folder for design ideas) and post one line in the director thread. The Director decides or asks Ty.
- Nothing yet: say what would settle it.
**Status:** done / proposed / waiting on Ty / dropped
```

Keep the questions list at the top of findings.md current. Cross a question off when it's answered, and add new ones as they come up. Save page copies, screenshots or mockups in your folder (`sources/` or `mockups/`) only when they help a decision.

## Rules that still apply
Back every claim: a tax or IRS fact needs an IRS.gov source. No emojis, use human-speak, and never write "made-up example". Don't post, send, DM or change anything live from a research run, except through the small-change path above. Never name the owner's family business or the family tie.

## Every run ends with
One quiet line in your own thread (`node ops/desk.mjs say --quiet --thread <your thread> "..."`): what you learned and what you'd change. The next stand-up shows the headline.
