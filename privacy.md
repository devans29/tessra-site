---
title: Tessra — Privacy Policy
layout: default
---

# Tessra — Privacy Policy

_Effective for Tessra v1.0. Last updated: 2026-05-22._

---

## Summary

**Tessra does not collect, store, or transmit any personal
data.** No accounts. No login. No analytics. No ads. No
third-party SDKs. No server. The app does not make network
requests of any kind. Everything you do in Tessra stays on your
device.

This policy explains what that means in detail — for you, and
for Apple's reviewers.

---

## What data Tessra collects

**None.** To be specific, here is every data category Apple's
App Store Privacy Nutrition Label lists, and what Tessra does
with each:

| Data category | Collected? |
|---|---|
| Contact info (name, email, phone, address) | No |
| Health and fitness data | No |
| Financial info (payment, credit, etc.) | No |
| Location (precise or coarse) | No |
| Sensitive info | No |
| Contacts | No |
| User content (messages, photos, audio, gameplay content, customer support correspondence) | No |
| Browsing history | No |
| Search history | No |
| Identifiers (user ID, device ID, advertising ID) | No |
| Purchase history | No |
| Usage data (product interaction, advertising data) | No |
| Diagnostics (crash data, performance data) | No |
| Other data | No |

Tessra's App Store Privacy Nutrition Label declares **"Data Not
Collected"** — the lowest-data answer Apple offers.

---

## Third-party data sharing

**None.** Tessra has zero third-party SDK integrations. No
analytics services (no Firebase, Mixpanel, Amplitude, or
similar). No advertising networks. No crash reporters. No
attribution services. The only external dependency in the build
is Apple's own iOS frameworks.

Because Tessra collects no data and integrates no third-party
SDKs, there is nothing to share — with anyone, for any purpose.

---

## Data stored on your device

Tessra saves a small amount of state locally on your iPhone so
the game remembers your settings and your career progression
between sessions. This data never leaves your device. It is
written to two separate on-device locations, both inside
Tessra's own sandbox:

**1. Preferences (`UserDefaults`).** Three small values:

- Audio mute preference
- Whether the pre-run tutorial has been completed
- The most recent pre-run loadout (modifier stack + chosen
  synergy), so returning players see their last selection
  pre-populated

Apple requires apps to declare the reason they access
`UserDefaults`. Tessra's declaration (visible in the
`PrivacyInfo.xcprivacy` manifest bundled in the app) cites
**reason code CA92.1** — "Access info from the same app, per
documentation." This is the standard reason for storing a
game's own preferences on the user's own device.

**2. Career progression (a single JSON file in Tessra's
Documents directory).** One file named `tessra-meta.json`
holds the cross-run state that gives the game continuity:

- Best-score records
- Career stats (total runs played, etc.)
- Unlock progression state
- Ranked-climb state (current rank, stars, season)
- Daily-challenge completion + streak history
- Marks balance and lifetime totals
- Cosmetic palette inventory and current selection

This file is written via Apple's standard `FileManager` API —
no required-reason API declaration is needed for writes to the
app's own Documents directory.

**Note on in-progress runs:** Tessra does *not* persist
mid-run state. If you close the app during a run, the run
ends. Only the outcomes of completed runs feed into the
progression file above.

You can clear all of this data at any time by deleting the app.

---

## Children's privacy

Tessra is rated **4+** by Apple's age-rating system. The app
contains no violence, no profanity, no suggestive content, no
gambling mechanics, and no in-app purchases.

Because Tessra collects no data from anyone — including
children — no additional children's-privacy provisions are
required beyond what is described in this policy. Tessra
complies with the U.S. Children's Online Privacy Protection
Act (COPPA), the EU General Data Protection Regulation (GDPR),
and equivalent regimes by virtue of collecting nothing.

---

## Policy updates

If Tessra's privacy posture ever changes — for example, if a
future version adds optional iCloud sync — this policy will be
updated and the "Last updated" date at the top will change.
Material changes will also be called out in the version's
"What's New" notes on the App Store.

The current version of this policy always lives at the URL
listed on Tessra's App Store page.

---

## Contact

Questions about this policy, or about Tessra's privacy
practices in general, can be sent to
**realcoremind@gmail.com**.

Expect a reply within a few business days.

---

_Tessra is built and supported by one developer. This policy is
written in plain English on purpose._
