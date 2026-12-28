# mSynchronX — Handoff

Prepared for Jonathan / RealGamerNewz, 2026-12-28.

## The setup that survives

- Owner account: **synchronizityx** (Jonathan's account — you own it, you keep it)
- Muse access: GitHub connector / Muse GitHub App, authorized by Jonathan on 2026-12-28
- No shared password. No login info in this file, on purpose.

Why: a shared GitHub account with the password written in a markdown file means anyone who gets the file owns the account, and if the email/recovery is not yours, you can lose the whole lab. The survivable version is boring and strong: your account, your recovery email, your 2FA, Muse gets repo access you can revoke anytime.

## What mSynchronX is

A separate side lab for Jonathan + Muse to collab in, without stepping on Grok Bot / Grok Build in the main Synchronizityx repos.

- Clone-alike, creepy-weepy think tank energy
- High-level ivory-tower wetlabs for intelligent game design
- Mega-swarm brainstorming: many small ideas, tested fast, survivors get promoted
- Radical couch-surfing OLED enjoyment: games built for the big screen, controller in hand, homies on the couch
- VR / metaverse experiments
- RealGamerNewz presents. Homies 4 life.

## Create it (Jonathan, 30 seconds)

GitHub's API integration would not let Muse create the repo directly (403: resource not accessible by integration), so the owner creates it:

1. Go to https://github.com/new
2. Repository name: `mSynchronX`
3. Owner: `synchronizityx`
4. Visibility: **Private** to start (we can flip it public when the lab has a face)
5. Add a README file: yes
6. Create repository
7. Then add it to Muse's access: GitHub Settings → Applications → Muse app → Repository access → include `mSynchronX`

Tell Muse "mSynchronX is live" and Muse will populate the README, mockups, and lab structure through the API — no password needed.

## Lab structure (mockup)

```text
mSynchronX/
  README.md              — the manifesto / front door
  HANDOFF.md             — this file: ownership, access, survival plan
  think-tank/            — raw ideas, swarm notes, ivory-tower memos
  wetlabs/               — prototypes and experiments
  mockups/               — visual mockups, UI concepts, key art
  couch-oled/            — couch-play / OLED-first design notes
  vr-metaverse/          — VR and metaverse experiments
  realgamernewz/         — RealGamerNewz media, posts, launch copy
  promotions/            — ideas that survived and got promoted to Synchronizityx
```

## Rules of the lab

1. Jonathan owns the account and the repos. Muse is a collaborator, never the owner.
2. Marketing + mockups + think-tank work by default. Core code/gameplay edits in WarRoom and Cave Master stay with Grok until Jonathan says Muse takes core work.
3. Nothing public without Jonathan's approval.
4. Ideas graduate from mSynchronX to Synchronizityx only when Jonathan promotes them.
5. No credentials in markdown, ever. Access is granted and revoked through GitHub itself.
