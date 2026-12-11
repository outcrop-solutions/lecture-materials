# The Bug Template

> Jokeioke’s bug issue template, copied exactly as it was on 10 December 2026. Source: Jokeioke’s `.github/ISSUE_TEMPLATE/bug.md`.

~~~~markdown
---
name: Bug
about: Something is broken. Usually its own work item; sometimes needs tasks beneath it.
title: ''
labels: 'bug'
type: Bug
---

**One sentence: what is broken, from the outside.**

<!--
Set as fields, not here: issue type = Bug, Teams (one or more — two is fine when the fix spans
surfaces), Status, Priority, Size, Sprint, blockedBy / blocking. See docs/work_breakdown.md.

A bug does NOT get a user story. Its context is the defect itself: how to reproduce it, what is
causing it, and how it will be fixed.

Never paste a user's real notes, bits or sets here. Describe the shape of the data instead.
-->

## How to reproduce

Numbered steps someone else can follow, with what they should see and what they see instead.
Name the surface (web app installed or in a browser, or the widget), the device, whether it was
online, and the data — "on an Android phone with the installed app, offline, a bit with two
sections where the second is folded away".

1.
2.

**Expected:**
**Actual:**

## Cause

Fill this once it is known; leave it empty while the bug is only reported. Name the file and the
mechanism, not just the symptom — this is the part that stops the same bug being fixed twice in two
places.

## The fix

What changes, and where. If the fix spans two surfaces and splits across teams, give this bug
**tasks** instead and let each task carry its own single team.

## Done when

- [ ] the reproduction above no longer reproduces
- [ ] a test that fails before the fix and passes after it

## References

Anything outside this repo that matters — a Vercel log entry, a screen recording of the failure.
Say what each link is **for**. Repo-internal references are paths, never github.com links.

<!-- ─────────── plan below this line · everything above is human-authored ─────────── -->
~~~~
