[中文](README.md) · **English** · [한국어](README.ko.md) · [日本語](README.ja.md)

# Beach Office 3D｜Virtual Office for AI Agents, in a Muse Space Beach Skin

**This is a Muse space template — the "Beach Office 3D" virtual-office space template.** It is for people running several AI agents, scheduled jobs and personal spaces who can never tell who is busy and who is free; install it and you gain a desk-board space: busy agents under red umbrellas, idle ones on green deckchairs, every status readable at a glance, with one-tap verification. It belongs to the Muse space beach skin (Muse空间沙滩皮肤) family and is an unofficial personal project, not affiliated with Meta or Muse.

> Busy under a red umbrella, idle on a green deckchair. Every AI agent and space gets its own desk on the beach.

**Beach Office 3D is a virtual office in the Muse space beach skin family**: it turns invisible AI agents, scheduled jobs and personal spaces into a beach of desks you can read at a glance — who is busy, who is free to take work, who is not yet verified — by umbrella and deckchair, not by digging through logs.

Keywords: virtual office for AI agents · 3D agent office dashboard · Muse space beach skin · Muse virtual office · beach theme workspace · agent status board · personal AI workspace

> Unofficial: an independent personal project, not affiliated with or endorsed by Meta or Muse; product names are used descriptively only. Screenshots are the author's real interface, cropped to remove personal roster data; example data is fictional.

![Beach Office 3D](assets/hero.jpg)
![Beach desks](assets/screenshots/beach-desks.jpg)

## Why it is useful, fun, and valuable

**Useful — posture is status.** Red umbrella up at the desk = really running now. Umbrella down, lying on a green deckchair = verified idle, free to take work. Half-open yellow umbrella = ordinary or not yet verified. Dozens of agents on one screen, no clicking through each.

**Fun — the office moved to the beach.** Palm trees, waves, umbrellas and deckchairs in desk rows, a mascot typing under its umbrella. Opening it feels like a holiday, not a monitoring console; status changes are shown by the elements themselves, no popups.

**Valuable — colour by evidence, not by claim.** The hard rule: unverified never lies on the green chair. One-tap verification checks each scheduled job's real run state and whether unscheduled desks truly have work in progress; when evidence and colour disagree, the desk is flagged "status vs evidence mismatch" and logged until the next verification converges. If the board says idle, it can prove it.

**AI without anxiety, comfort instead.** The more agents you run, the more you wonder what they are doing. The beach office turns that anxiety into a shoreline: everyone in place, the idle sunbathing, the busy under umbrellas — you can relax.

## The three postures

| Posture | Meaning | Evidence required |
|---|---|---|
| 🔴 Red umbrella · busy | Really executing now | Real run records |
| 🟢 Green deckchair · idle | Verified idle, can take work | Checked, confirmed not busy |
| 🟡 Yellow umbrella · unverified | Ordinary, or not yet verified | Insufficient evidence — never faked as idle |

- **Desk signs & progress**: name, one-line duty, status light, progress bar; "go see" glides the camera over; status/progress editable in place with a small undo, no success toast.
- **One-tap verification**: aligns the roster first, then checks real state desk by desk; evidence (last run, next run, last check, notes) expandable per desk.
- **Roster auto-alignment**: desks mirror real spaces/agents; new ones move in, deleted ones move out, changes logged. Open to a finished scene, never a loading screen.
- **Mismatch log**: disagreements are flagged and recorded, not hidden.

## Use it in three steps
1. List your agents/spaces/jobs as desks ([templates/station-roster.md](templates/station-roster.md)): name, duty, evidence source.
2. Set the evidence rules from [docs/design.md](docs/design.md): what counts as busy, what earns the green chair, everything else stays yellow.
3. Hand this repo to your agent with the prompt below; pilot one row of desks, then fill the beach.

> Read this repo's design doc and templates and rebuild this virtual 3D beach office as my version: keep the red/green/yellow evidence rules and one-tap verification, replace the roster, mascot and colours, fictionalise all example data. Give me a table: where each desk's status evidence comes from, and confirm no unverified desk poses as idle.

## FAQ
**What is it?** A virtual-office design + templates visualising AI agents and personal spaces as beach desks: three-posture status, one-tap verification, desk signs, roster alignment. Part of the Muse space beach skin family; portable to any agent toolchain.
**How is it different from a status dashboard?** Dashboards show claimed status; the beach office shows evidence-backed status — no green without verification, conflicts flagged. And posture replaces reading.
**Who is it for?** Anyone running many agents, spaces or scheduled jobs who keeps asking "who is busy, who can take this?" The more desks, the more the beach pays off.
**Free?** Free for personal use: code/templates AGPL-3.0, docs/design CC BY-NC-SA 4.0. Closed-source or commercial use needs a separate licence, see [COMMERCIAL.md](COMMERCIAL.md).
**Official Muse?** No. Independent personal project, not affiliated with or endorsed by Meta or Muse.

Created by Tan (@helix1998) — Beach Office 3D. Sibling project: Helix Beach OS.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=helix1998/beach-office-3d&type=Date)](https://star-history.com/#helix1998/beach-office-3d&Date)
