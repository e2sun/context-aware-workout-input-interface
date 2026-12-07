# Prediction Rules

### Lists the specific rule-based logic used to rank and order prediction chips based on the current workout context.

The predictions are completely rule-based and only use the workout line or block that the user is currently entering.

In most cases, the app does not remove options. It just changes the order so that the choices that are more likely to be useful appear first. Any chips that are not specifically ranked keep their normal order after the preferred options.

The main ranking rules are stored in:

- `src/grammar/swimVocab.js`
- `src/grammar/gymVocab.js`

Shared ranking helpers are in:

- `src/grammar/rank.js`

# Swimming Rules

## Reps

At the beginning of a swim line, there is no other context yet, so the order is fixed:

`4, 8, 6, 10, 2, 3, 12, 16, 1`

## Distance Based on Reps

The number of repetitions affects which distances appear first.

| Reps | Distance order |
|---|---|
| 1–2 | 200, 100, 50, 25 |
| 3–4 | 100, 200, 50, 25 |
| 5–8 | 50, 100, 25, 200 |
| 9 or more | 25, 50, 100, 200 |

For example, if the user enters `8`, shorter distances like `50` are moved toward the front. If the user enters only a few repetitions, longer distances are ranked higher.

## Stroke Based on Distance

The distance is then used to rank the stroke options.

| Distance | Stroke order |
|---|---|
| Up to 25 | Free, Kick, Fly, Drill, Back, Breast, Pull, Choice, IM |
| 26–50 | Free, Kick, Back, Breast, Fly, Drill, Pull, Choice, IM |
| 51–150 | Free, IM, Kick, Pull, Back, Breast, Drill, Choice, Fly |
| 151 or more | Free, Pull, IM, Choice, Kick, Back, Breast, Drill, Fly |

Shorter distances place options like Kick and Fly closer to the front, while longer swims move options like Pull and IM higher.

## Effort Based on Distance and Stroke

Effort suggestions depend mainly on the distance.

| Distance | Effort order |
|---|---|
| Up to 50 | Fast, Sprint, Build, Moderate, Easy, Descend |
| 51–150 | Moderate, Fast, Descend, Build, Easy, Sprint |
| 151 or more | Moderate, Build, Descend, Easy, Fast, Sprint |

If the selected stroke is `Drill` or `Choice`, `Easy` and `Moderate` move to the front regardless of distance.

## Equipment Based on Stroke

Equipment is ranked based on the selected stroke.

| Stroke | Equipment order |
|---|---|
| Free | Paddles, Fins, Snorkel, Pull Buoy, Kickboard |
| Back | Fins, Paddles, Snorkel, Pull Buoy, Kickboard |
| Breast | Snorkel, Paddles, Pull Buoy, Kickboard, Fins |
| Kick | Kickboard, Fins, Paddles, Snorkel, Pull Buoy |
| Pull | Pull Buoy, Paddles, Snorkel, Fins, Kickboard |
| Drill | Fins, Snorkel, Paddles, Pull Buoy, Kickboard |
| Fly, IM, Choice | Fins, Paddles, Snorkel, Pull Buoy, Kickboard |

## Interval Based on Distance, Stroke, Effort, and Equipment

The interval prediction uses multiple parts of the workout as context.

The basic estimate is:

`estimate = distance × 0.9 sec/yd × stroke factor × effort factor × equipment factor`

### Stroke Factors

| Stroke | Factor |
|---|---|
| Free | 1 |
| Pull | 1 |
| Back | 1.1 |
| Choice | 1.1 |
| IM | 1.15 |
| Breast | 1.2 |
| Fly | 1.25 |
| Kick | 1.35 |
| Drill | 1.4 |

### Effort Factors

| Effort | Factor |
|---|---|
| None or Moderate | 1 |
| Fast | 1.05 |
| Build | 1.05 |
| Easy | 1.1 |
| Descend | 1.1 |
| Sprint | 1.25 |

The effort factor is meant to change the send-off interval, not directly represent swim speed. For example, Sprint gets a larger factor because the swimmer may need more recovery between repetitions.

### Equipment Factors

| Equipment | Factor |
|---|---|
| Fins | 0.9 |
| Paddles | 0.95 |
| None, Snorkel, Pull Buoy, or Kickboard | 1 |

After the estimate is calculated, it is rounded to a pace-clock-friendly value.

| Distance | Rounded to the nearest |
|---|---|
| Up to 100 | 5 seconds |
| 101–200 | 15 seconds |
| 201 or more | 30 seconds |

The interval chips are created in three steps:

1. Start with the preset intervals for that distance.
2. Add the rounded estimate if it is not already included.
3. Sort the chips based on how close they are to the original estimate.

If a custom distance does not have preset intervals, the app shows the rounded estimate and one interval on either side of it. Values of zero or below are not shown.

### Preset Intervals

| Distance | Preset intervals |
|---|---|
| 25 | :25, :30, :35, :40 |
| 50 | :40, :45, :50, :55, 1:00 |
| 75 | 1:05, 1:10, 1:15, 1:20 |
| 100 | 1:30, 1:40, 1:45, 2:00 |
| 150 | 2:15, 2:30, 2:45 |
| 200 | 2:45, 3:00, 3:15, 3:30 |
| 300 | 4:00, 4:30, 5:00 |
| 400 | 5:30, 6:00, 6:30 |
| 500 | 7:00, 7:30, 8:00, 8:30 |

### Interval Examples

| Workout | Estimate | Chip order |
|---|---|---|
| `8 x 50 Free` | 45 sec | :45, :40, :50, :55, 1:00 |
| `8 x 50 Kick` | 60.75 sec | 1:00, :55, :50, :45, :40 |
| `8 x 50 Free Sprint` | 56.25 sec | :55, 1:00, :50, :45, :40 |
| `4 x 100 Free` | 90 sec | 1:30, 1:40, 1:45, 2:00 |
| `4 x 100 Kick` | 121.5 sec | 2:00, 1:45, 1:40, 1:30 |
| `4 x 100 Drill` | 126 sec | 2:05 (added), 2:00, 1:45, 1:40, 1:30 |
| `8 x 50 Kick w/ Fins` | 54.68 sec | :55, :50, 1:00, :45, :40 |
| `4 x 100 Free w/ Paddles` | 85.5 sec | 1:25 (added), 1:30, 1:40, 1:45, 2:00 |

## Rest Based on Distance and Effort

Rest suggestions depend on the swim distance.

| Distance | Rest order (seconds) |
|---|---|
| Up to 50 | 15, 10, 20, 30 |
| 51–100 | 15, 20, 10, 30 |
| 101–200 | 20, 15, 30, 10 |
| 201 or more | 30, 20, 15, 10 |

If the effort is `Sprint`, the order is always:

`30, 20, 15, 10`

## Swimming Blocks

Swimming blocks use most of the same rules as normal swim lines.

- Block items use the same stroke, effort, equipment, and interval rules.
- Rest for the full block is based on the total distance of one round.
- For example, `100 Free + 8 x 25 Kick + 50 Free` counts as 350 yards.
- If any item in the block uses `Sprint`, the block uses the Sprint rest order.
- Strokes already used in the block are not pushed to the end because repeating strokes is common in swim sets.

# Gym Rules

## Sets

At the beginning of a gym line, the set order is fixed:

`3, 4, 5, 2`

## Reps Based on Sets

The number of sets affects which rep counts are shown first.

| Sets | Reps order |
|---|---|
| 1–3 | 10, 12, 8, 5 |
| 4 | 8, 10, 12, 5 |
| 5 | 5, 8, 10, 12 |
| 6 or more | 10, 8, 12, 5 |

Block items do not have a set count, so their rep order is fixed:

`10, 12, 15, 8, 20, 5`

## Exercise Based on Reps

The rep count affects which exercises are ranked first.

| Reps | Exercise order |
|---|---|
| 1–6 | Deadlift, Squats, Bench Press, Shoulder Press, Rows, Pull-Ups, Bicep Curls, Lunges, Push-Ups, Sit-Ups |
| 7–12 | Bench Press, Squats, Rows, Shoulder Press, Pull-Ups, Deadlift, Lunges, Bicep Curls, Push-Ups, Sit-Ups |
| 13 or more | Push-Ups, Sit-Ups, Lunges, Bicep Curls, Squats, Rows, Shoulder Press, Bench Press, Pull-Ups, Deadlift |

Lower rep ranges prioritize heavier compound exercises, while higher rep ranges move bodyweight and accessory exercises closer to the front.

## Weight Based on Exercise and Reps

Each exercise has a list of preset weights.

The system calculates a target weight somewhere between the lightest and heaviest preset:

`target = lightest + position × (heaviest − lightest)`

The position depends on the number of reps.

| Reps | Position |
|---|---|
| 1–5 | 0.75 |
| 6–10 | 0.5 |
| 11 or more | 0.25 |

The preset weights are then sorted by how close they are to the target.

If two weights are equally close, the lighter one is shown first.

### Preset Weights

| Exercise | Preset weights (lb) |
|---|---|
| Bench Press | 95, 115, 135, 155, 185 |
| Squats | 95, 135, 185, 225 |
| Deadlift | 135, 185, 225, 275 |
| Shoulder Press | 15, 20, 25, 30, 45 |
| Rows | 15, 20, 25, 30 |
| Bicep Curls | 15, 20, 25, 30 |
| Push-Ups, Lunges, Pull-Ups, Sit-Ups | None (bodyweight) |

### Bench Press Examples

| Workout | Target | Chip order (lb) |
|---|---|---|
| `4 x 5` | 162.5 | 155, 185, 135, 115, 95 |
| `4 x 8` | 140 | 135, 155, 115, 95, 185 |
| `4 x 12` | 117.5 | 115, 135, 95, 155, 185 |

## Rest Based on Exercise and Reps

Each exercise is assigned to a rest tier.

| Tier | Exercises |
|---|---|
| 0 | Bicep Curls, Push-Ups, Sit-Ups |
| 1 | Shoulder Press, Rows, Pull-Ups, Lunges |
| 2 | Squats, Bench Press |
| 3 | Deadlift |

The rep count can move the exercise up or down one tier.

| Reps | Tier change |
|---|---|
| 1–5 | +1 |
| 6–14 | None |
| 15 or more | −1 |

The final tier always stays between 0 and 3.

### Rest Order by Tier

| Final tier | Rest order |
|---|---|
| 0 | 60 sec, 30 sec, 90 sec, 2 min, 3 min |
| 1 | 90 sec, 60 sec, 2 min, 30 sec, 3 min |
| 2 | 2 min, 3 min, 90 sec, 60 sec, 30 sec |
| 3 | 3 min, 2 min, 90 sec, 60 sec, 30 sec |

If an exercise does not have a listed tier, it uses tier 1.

The current interface does not support custom exercise names yet, but this default keeps the rule ready if that feature is added later.

## Gym Blocks

Gym blocks use the same general prediction rules as normal gym lines.

- Block items use the same exercise and weight rules.
- Exercises that have already been used in the block move to the end of the row, but they can still be selected.
- Block rest is based on the highest final rest tier of any exercise in the block.

# Rules Used by Both Sports

## First Typed Number

The first number entered can represent either part of a repeated set or a single workout item.

The app uses a simple rule to decide which row should appear first.

| Sport | Condition | Row shown first |
|---|---|---|
| Swim | Number is a multiple of 25 | `Single` |
| Swim | Any other number | `Set` is the only row |
| Gym | Number is above 6 | `Single` |
| Gym | Number is 6 or below | `Reps` |

For example, entering `100` in swim mode is more likely to mean a single `100 Free` than `100 x 25`, so the Single row appears first.

## Typed Values

Users are not limited to the preset chips.

- A typed value replaces the preset options for the current slot.
- Typed distances and rep counts are still used as context for later predictions.
- For example, a typed swim distance of `300` uses the `151 or more` stroke-ranking rule.
- A typed weight does not change the rest ranking because rest is based on the exercise and rep count.

## Chips That Are Not Ranked

Not every button in the interface uses prediction ranking.

The following stay in a fixed order:

- the main swim and gym entry rows, except for the first-number rule
- `Done`
- the `n × (` block option
- `+ Add`
- `+ Add Exercise`
- `Finish Block`

The distance chips for starting a single swim also stay fixed in this order:

`100, 200, 300, 400, 500`
