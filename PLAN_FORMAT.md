# LiftLab plan format (`liftlab-plan/1`)

A coach (a person or an AI session) writes a week of training as one JSON file. In LiftLab,
**Settings → Coach plan → Import plan** reads it, shows a preview of what will change, and applies it
only when you tap **Apply**.

Importing a plan:

- adds or updates **Planned** workouts and **Saved workouts**, matched by `key`;
- may add **custom exercises** the plan needs;
- never changes logged workouts, body weight or settings;
- can be undone once (Settings → Undo last plan import);
- is safe to repeat: importing the same file again changes nothing.

Plan files hold personal training data. Keep them out of this repository.

## File

```json
{
  "schema": "liftlab-plan/1",
  "key": "2026-W50",
  "label": "Week of Dec 7",
  "created": "2026-12-06",
  "units": "lbs",
  "custom": [],
  "planned": [],
  "templates": []
}
```

| Field | Required | Meaning |
|---|---|---|
| `schema` | yes | Always `"liftlab-plan/1"`. |
| `key` | no | An id for the plan, such as the ISO week. |
| `label` | no | Shown in the preview, on each planned workout and in the log ("From Week of Dec 7"). Defaults to `key`. |
| `created` | no | The date the plan was written. For your own records. |
| `units` | no | `"lbs"` (default) or `"kg"`. Every `w` in the file uses this unit. |
| `custom` | no | Exercises the plan needs that are not built in (see below). |
| `planned` | one of these two | Workouts on given days. |
| `templates` | one of these two | Saved workouts, which can be started on any day. |

## Planned workouts and saved workouts

```json
{
  "key": "2026-W50-mon",
  "date": "2026-12-07",
  "name": "Mon · Squat + Push",
  "type": "full",
  "sections": [
    { "kind": "straight", "exs": [
      { "ex": "goblet-squat", "sets": 3, "r": 10, "w": 40, "note": "3 s down, pause at the bottom" },
      { "ex": "Incline Push-Up", "sets": 3, "r": 12 },
      "plank"
    ]},
    { "kind": "superset", "exs": [
      { "ex": "db-row", "sets": 3, "r": 12, "w": 35 },
      { "ex": "Band Pull-Aparts", "sets": 3, "r": 15 }
    ]}
  ]
}
```

Saved workouts (`templates`) use the same fields without `date`.

- **`key`**: required, and unique within the file. It is how a later import finds this workout again,
  so keep it stable, for example `<week>-<day>`.
  - A key that matches a workout already **logged** (or in progress) is skipped, as "Already done".
  - A key that matches a workout still **planned** updates it.
- **`date`**: `YYYY-MM-DD`. If the workout was moved in the app, the moved day is kept on re-import.
- **`type`**: one of `upper`, `lower`, `push`, `pull`, `full`, `arms`, `core`, `cond`. If it is missing
  or unknown, the workout is shown as full body.
- **`sections[].kind`**: one of the following:
  - `warmup`, `straight`, `superset`, `giant`, `circuit`, `hiit`;
  - `emom`, `amrap`, `cardio`, `pyramid`, `finisher`, `stretch`.
- **`exs`**: a list. Each item is an exercise reference string, or an object with these fields:

| Field | Meaning | Limits |
|---|---|---|
| `ex` | Exercise reference (see below). | required |
| `sets` | Target sets. | whole number 1–12 |
| `r` | Target reps, or **seconds** for timed and cardio exercises. | 0–100 reps, 0–3600 s |
| `w` | Target weight **per hand** for dumbbell pairs, in the file's `units`. | ≥ 0. Above 300 lb gets a warning. |
| `note` | A coaching cue shown with the exercise while logging. | 120 characters. Longer notes are shortened, with a warning. |

## Exercise references

A reference is resolved in this order. Name matching ignores case and extra spaces.

1. A built-in exercise id, such as `goblet-squat`, `db-row` or `plank`.
2. An exercise defined in the file's own `custom` list, by `key`, `name` or one of its `aliases`.
3. One of the user's own custom exercises, by its key, then by its name.
4. A built-in exercise, by its name.

If any reference cannot be resolved, **the whole import is refused and nothing changes**. The
message names the exercise, so the file can be fixed.

## Custom exercises

```json
{
  "key": "db-rdl",
  "name": "Dumbbell Romanian Deadlift",
  "aliases": ["Dumbbell RDL"],
  "m": ["Hamstrings", "Glutes"],
  "eq": "Dumbbell",
  "r": "L",
  "p": ["hinge"],
  "hands": 2
}
```

How a definition is matched:

- If the user already has an exercise with the same `key`, `name` or alias, **theirs is used**. Its
  history stays with it.
- If the definition's `hands` differs from theirs, `hands` is updated (the preview says so). This also
  changes the volume of past workouts with that exercise.
- If nothing matches, the exercise is created.

| Field | Meaning |
|---|---|
| `key` | A stable id for the exercise across plans. |
| `name` | The display name. |
| `aliases` | Other names it may already have in the app. |
| `m` | Muscle groups. At least one of these: `Chest`, `Back`, `Shoulders`, `Biceps`, `Triceps`, `Forearms`, `Quads`, `Hamstrings`, `Glutes`, `Calves`, `Core`, `Conditioning`. |
| `eq` | The equipment. One of these: `Barbell`, `Dumbbell`, `Cable`, `Bands`, `Machine`, `Cardio`, `Bodyweight`, `Kettlebell`, `Other`. |
| `r` | The region: `U` (upper), `L` (lower) or `F` (full). |
| `p` | The pattern, such as `push`, `pull` or `hinge`. |
| `bw` | `true` for bodyweight. |
| `t` | `true` if it is timed (`r` is in seconds). |
| `dist` | `true` for distance cardio. |
| `sides` | `true` if it is timed per side, like a side plank. The timer runs each side. |
| `hands` | `2` when `w` is per hand and volume should count both, as with a pair of dumbbells. Otherwise `1`. |

## What comes back

Each logged workout can be shared from its detail sheet:

- **Share Workout Log** gives markdown. When the workout came from a plan, it has a `Plan:` line, and
  each exercise line ends with the target, for example `— plan 3×10 @ 40, note`. Swaps
  (`— swapped from …`) and per-set RPE are added at the end of the line too.
- **Share Workout (.json)** gives `liftlab-workout/1`. It contains:
  - ids and names;
  - each set, with weight in lb, reps or seconds, distance, done, RPE and the time it was checked off;
  - the plan `src` and each exercise's `target`;
  - any `swappedFrom`;
  - active and paused minutes, and notes.
