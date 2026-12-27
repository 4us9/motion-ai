# Motion AI

A live AI coach for Hevy lifters. Point your phone at yourself, pick a lift, and Juno or Cole watches the rep, calls out form faults by voice, and sends the finished workout back to your Hevy log.

Built by Austin and Pratheesh for the Hevy hackathon. Framework: Flutter.

## Design

**App design (all screens, both coaches, 28 lifts):**
https://claude.ai/artifact/NLL6MMwsRt1bhQhexCFYfa

Look and feel that is locked in:

- Motion AI wave logo, cobalt `#1D3BF2`, Archivo typeface
- Two stylised 3D coaches, each wearing the wave logo
  - **Juno**: white crop top with blue logo, grey leggings, dark ponytail, white trainers
  - **Cole**: blue tee with white logo, grey shorts, white trainers
- Moving coach clips on the home, coach, setup, fix, rest and lift-picker screens

## What is in this folder

| File | What it is |
|---|---|
| `README.md` | This page |
| `PLAN.md` | Build order for the hackathon, Hevy first |
| `VOICES.md` | How Juno and Cole get their voices, and what it costs |

Still to add:

- `TECH.md`: the full design doc for Flutter (models, packages, Hevy API). The existing tech doc was written for Swift and is out of date.
- `assets/coaches/`: the 28 exercise clips and their cut-out versions, exported from the design work

## Lifts covered

Squat, bench press, deadlift, lat pulldown, overhead press, barbell row, lateral raise, leg extension, leg press, barbell curl, tricep pushdown, incline dumbbell press, dumbbell curl, pull-up, seated cable row, hip thrust, leg curl, dumbbell row, dumbbell shoulder press, Romanian deadlift, hammer curl, cable chest fly, dumbbell bench press, face pull, push-up, reverse lunge, dip, skipping rope.

The order follows how often each lift is logged (StrengthLog's most-popular list: https://www.strengthlog.com/most-popular-exercises/).

## Ground rules

- Everything starts from and returns to Hevy. Motion AI is not a separate workout tracker.
- No real people's likenesses or voices, no third-party brand marks, none of Hevy's own design files.
- Paid generation credits are never spent without asking first.
