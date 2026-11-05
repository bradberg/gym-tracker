Workout program spec — please fill this in
I'm having a workout tracker web app built for me (a simple, private, mobile-friendly page — no account, no ads, just my program with checkboxes and weight tracking). The person building it needs the program content in a specific structured format so it drops straight into the app. Please design my program based on my goals below, then output it in the exact format requested at the bottom — that part matters more than usual, since it gets parsed directly into the page.

About me (fill in / adjust as needed)
Primary goal: [e.g. general strength + fat loss, muscle gain, athletic performance, return-to-gym after time off]
Experience level: [beginner / returning after a break / intermediate / advanced]
Days per week I can train: [e.g. 3, 4, 5]
Typical session length: [e.g. 45–60 min]
Equipment access: [full commercial gym / home gym — list equipment / bodyweight only]
Injuries, pain, or movements to avoid: [list, or "none"]
Anything I specifically want included or excluded: [e.g. "must include cardio," "no running," "want a bench press progression"]
Structural requirements
Organize the program into named training days (a "split") that fits my days/week and goals — e.g. Day A / Day B / Day C, or Push/Pull/Legs, or upper/lower, or whatever's most appropriate. Don't force a specific split; pick what fits.
Each strength day: roughly 4–7 exercises, ordered the way I'd actually do them (compound lifts before accessories, warm-up cardio first if used).
If cardio is part of the goal, it can be its own day(s) or a block within a lifting day.
Give the program a short name and a one-line philosophy statement (e.g. "More cardio, more core, more knee stability. Enough lifting to support it.") — one sentence describing what this program is optimizing for.
Per-exercise fields (required — this is what gets parsed)
For every exercise, give me:

Day — which training day it belongs to
Name — exercise name
Equipment — one of: Free Weight, Machine, Home/Bodyweight
Type — one of: Strength (sets x reps) or Cardio (time-based)
If Strength:
Sets (2–4 typical)
Rep range (e.g. "8 to 12")
Suggested weekly weight increment in lbs if the lift feels easy (small and lift-appropriate — e.g. 5 lbs for a press, 10 for a leg press; bodyweight moves can use "0" or a rep-increase instead)
If Cardio:
Duration range in minutes
The metric worth tracking (e.g. "time to 2 miles," "avg heart rate," "distance at 20 min")
Cue — one or two sentences of form/technique coaching for that exercise
Do not suggest specific starting weights — I'll fill those in myself once I try each lift in the gym. Just give rep ranges, sets, and progression logic.

Output format
Please output the whole program as a single markdown table, one row per exercise, with these exact columns:

| Day | Exercise | Equipment | Type | Sets | Reps/Duration | Weekly Increment | Cue |
Put the program name and one-line philosophy as a heading above the table. That's it — once I have this table, I'll hand it back and get my tracker built.