---
title: "Perseus"
aliases:
  - perseus
type: area
created: "2026-12-15"
last_updated: "2026-12-23"
status: active
intention: "Perseus supports personal reference information, including contact details, form-filling particulars, health and support information."
tags:
  - area/perseus
priority: medium
next_action: "check whether the next scheduled Health Connect capture succeeds; keep personal contact and medication details marked unverified until a current source is available."
due_date: null
review_date: 2026-12-26
---
# Perseus

See [[Directory]] for related locations and selected source files.

## Name

Perseus is the Greek hero who defeated Medusa and the name of a constellation traditionally depicted as the hero. The Area keeps practical reference information close at hand for everyday tasks.

## Responsibility

Perseus supports personal reference information, including contact details, form-filling particulars, health and support information.

## Current Concern

Keep a concise health reference and record medication check-offs when a dose is taken. Verify details against current prescription information.

## Next Action

Review current medication and vitamin details and confirm what belongs in the health reference.

## Sources And Boundaries

Detailed records are stored in the [[Cerebrum/Resources/Drive-Folders/perseus-drive-folder|Perseus Drive folder]].

Keep credentials, official identifier values and detailed medical records out of this overview.

## Quick References

- No separate Personal Details or Health Reference note is present in the live Perseus area. The Health Tracker has a populated `Health Context` timeline, but it is not a verified current contact or medication profile. Keep contact and medication details marked unverified until a current source is available; keep detailed identifiers and medical information out of this overview.
- [Perseus Health Tracker](https://docs.google.com/spreadsheets/d/1QEU_Vatu-hNgJS8TQR5_Iy9fLD0ovepXAiJwljLSqzM/edit) was last modified at 07:12 UTC on 21 December. Its latest `Lucian Capture` row was received at 07:12 UTC for the 14-21 December period. Captures recorded 15-20 December are marked Health Connect unavailable; the workbook does not record the cause. A manual sync at 20:18 UTC succeeded, added five calls and four texts to the Communications Log, and completed a Health Connect read without adding a new health row. `Daily Data` is empty, so use `Lucian Capture` for health status.
- The [Google Health export folder](https://drive.google.com/drive/folders/1TeAVYmKdWVkjAnX-xF95HRHkJLTV6Mmr) contains health data folders. Its Fitbit `user_profile.csv` is account metadata, not a current personal contact or medication reference; no current medication list has been verified there.
- Athena was checked on the connected Pixel 6 at 20:14 UTC on 21 December. Its Settings screen reports "Ready for daily sync"; Android reports the Health Connect background, sleep, steps, weight, and heart-rate read permissions granted. The 20:18 manual sync completed a Health Connect read. The `lucian-daily-sync` WorkManager job is enqueued for 05:59:47 UTC on 22 December (06:00 Europe/London) and requires a validated internet connection. This verifies permission and schedule readiness, but not the future run's outcome. The manual sync added no new health row, so the tracker still shows its 07:12 capture; this does not explain or recover captures marked unavailable on 15-20 December.
- [Communications Log](https://docs.google.com/spreadsheets/d/1jmRoRM0xhKMh4_t-4OSscwqlLiUn8uhXa0zJNoag1mQ/edit) holds communication records for review.
- The [Perseus Health Drive folder](https://drive.google.com/drive/folders/1aWPQGxk2afo5Q5CJh_jft1w17rrQeaIu) contains the Health Tracker, PIP folder, and Google Health folder.
