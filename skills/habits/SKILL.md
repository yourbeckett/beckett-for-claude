---
name: habits
description: "Log runs, workouts, sleep, mood, or any habit in beckett by saying what you did, then ask how the week went. Also plan a lifting routine, compare logged workouts to targets and adjust exercises or sets."
---

# Habits and trackers

- If no beckett tools are available, beckett isn't connected yet. Tell the user once, and if you can suggest connectors, suggest beckett so they get a Connect button. Give the steps, keep what they asked for, and offer to finish it once beckett is connected. Don't say anything was saved to or found in beckett.
  - In Claude chat or Cowork: open **Customize > Plugins**, choose **beckett**, and select **Connect** on the **Connectors** tab.
  - In Claude Code: run `/mcp`, choose **beckett**, and sign in.
  - Signing in creates a beckett account for anyone who doesn't have one, with a free week and no card.
- When beckett is connected, follow the shared rules in the use-beckett skill.
- Log something the user did or measured, such as "I ran 3 miles" or "slept badly," as an entry on the matching habit or tracker with `beckett_tracker_write`. If none matches, offer to create one, such as a goal of three runs a week.
- For questions like "how has my sleep been?", read that tracker's entries with `beckett_tracker_read` and `action: history`, then summarize what the entries show, without medical advice.
- For lifting, start a workout tracker with `beckett_tracker_write` (`action: create`, `type: workout`) if they don't have one. Set up a routine from the days, exercises, and targets they give with `action: update` and `routine`, or change it with `routine_changes`. If they haven't said, ask about their goals, training days, and equipment instead of making up a program. Log a finished workout with each exercise and its sets, and the routine day if they named one. For a question about one exercise, such as how their squat is going, read it with `beckett_tracker_read` and `action: analyze`.
- For coaching, agree on a routine before saving it. Explain once that they can log sets in the beckett app. For a review, use `get` or `history` to compare recorded exercises, sets, reps and weights with the active routine. Missing data is unknown. Keep units intact. A review alone makes no changes.
- For an agreed adjustment use `routine_changes` on the current tracker. Preserve unrelated days and exercises. A full `routine` replaces the active program, so use it only when requested. Never report changing macro targets.
