# Workout Grammar
### Explains the structure of supported workouts, the input stages, formatting rules, and how users move through the interface.

The app treats each workout as a sequence of different parts, such as reps, distance, stroke, effort, weight, or rest. As the user fills in each part, the app moves to the next stage and updates the prediction chips.

The chip lists in this file describe what options are available at each stage. The ranking rules that decide which chips appear first are explained in [prediction-rules.md](prediction-rules.md).

## 1. Workout Settings

The current version supports two sports:

| Setting | Values | Notes |
|---|---|---|
| Sport | **Swim**, **Gym** | Selected before entering the workout |
| Pool unit | yd | Fixed to yards in the current version |
| Weight unit | lb | Fixed to pounds in the current version |

Future versions could allow users to switch between units such as yards and meters or pounds and kilograms.

## 2. Workout Structure

### Swimming

Swimming workouts use the following general format:

`[Reps x] Distance Stroke [Effort] [Equipment] [Interval | Rest]`

For example:

`8 x 50 Free Sprint w/ Fins @ :55`

A swim can also be entered without a repetition count:

`100 Free`

In this case, the user can choose a distance chip or type a multiple of 25 and then choose a stroke.

| Part | Required? | Prediction chips | Custom entry | Example |
|---|---|---|---|---|
| Reps | Yes | 1, 2, 3, 4, 6, 8, 10, 12, 16 | Number pad | `8 x` |
| Distance | Yes | 25, 50, 100, 200 | Number pad | `8 x 50` |
| Stroke / Type | Yes | Free, Back, Breast, Fly, IM, Kick, Pull, Drill, Choice | None currently | `8 x 50 Free` |
| Effort | Optional | Easy, Moderate, Fast, Sprint, Build, Descend | None currently | `8 x 50 Free Sprint` |
| Equipment | Optional | Fins, Paddles, Snorkel, Pull Buoy, Kickboard | None | `8 x 50 Free w/ Fins` |
| Interval or Rest | Optional | Interval based on distance, or 10, 15, 20, 30 sec rest | Time input | `@ :45` or `, 15 sec rest` |

Only one of interval or rest can be added to the same swim line.

### Gym

Gym workouts use:

`[Sets x] Reps Exercise [Weight] [Rest]`

For example:

`4 x 8 Bench Press @ 135 lb, 2 min rest`

A gym entry can also be a single set:

`20 Push-Ups`

| Part | Required? | Prediction chips | Custom entry | Example |
|---|---|---|---|---|
| Sets | Yes | 2, 3, 4, 5 | Number pad | `4 x` |
| Reps | Yes | 5, 8, 10, 12 | Number pad | `4 x 8` |
| Exercise | Yes | Bench Press, Squats, Deadlift, Shoulder Press, Push-Ups, Lunges, Pull-Ups, Rows, Bicep Curls, Sit-Ups | None currently | `4 x 8 Bench Press` |
| Weight | Optional | Depends on exercise | Number pad | `@ 135 lb` |
| Rest | Optional | 30 sec, 60 sec, 90 sec, 2 min, 3 min | Time input | `, 2 min rest` |

Block items use the rep options:

`5, 8, 10, 12, 15, 20`

## 3. Repeated Blocks

Both sports support repeated workout blocks.

The general format is:

`Rounds × (Item + Item [+ Item ...]) [Rest]`

For example:

`3 × (100 Free + 50 Kick + 25 Free Sprint)`

or:

`3 × (10 Squats + 10 Push-Ups + 20 Lunges)`

| Part | Requirement | Example |
|---|---|---|
| Swim items | At least 2 | `8 x 25 Free`, `100 Free` |
| Gym items | At least 2 | `10 Squats`, `10 Squats @ 95 lb` |
| Separator | Added automatically | ` + ` |
| Rounds | Entered first | `3 × (` |
| Block rest | Optional | `, 1 min rest` |

A block is entered in the same order that it is written.

For example, after entering `3`, the user can choose:

`3 × (`

This opens the repeated block.

There is no separate Start Block button.

Some additional block rules:

- swim items can include effort, equipment, and interval
- gym items can include weight
- rest is added to the entire block rather than individual items
- blocks cannot be nested inside other blocks
- once equipment or interval has been selected for a swim item, earlier optional parts are no longer shown

## 4. Swim Interval Options

The app has preset interval chips for common swimming distances.

| Distance | Interval chips |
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

The app can also add a predicted interval if the estimated value is not already one of the presets.

For example:

`4 x 100 Drill`

can add:

`@ 2:05`

If a typed distance does not have preset intervals, such as `125`, the app creates suggestions around the estimated interval instead.

## 5. Gym Weight Options

Gym weight suggestions depend on the selected exercise.

| Exercise | Weight chips (lb) |
|---|---|
| Bench Press | 95, 115, 135, 155, 185 |
| Squats | 95, 135, 185, 225 |
| Deadlift | 135, 185, 225, 275 |
| Shoulder Press | 15, 20, 25, 30, 45 |
| Rows, Bicep Curls | 15, 20, 25, 30 |
| Push-Ups, Pull-Ups, Lunges, Sit-Ups | Bodyweight |

Bodyweight exercises skip the weight step and move directly to rest or Done.

## 6. Formatting

Both the prediction interface and the standard keyboard version use the same output format so the entries can be compared consistently.

| Element | Format | Example |
|---|---|---|
| Repetition symbol | lowercase `x` with spaces | `8 x 50` |
| Block rounds | `×` | `3 × (` |
| Effort | after stroke | `50 Free Sprint` |
| Equipment | `w/` followed by equipment | `50 Free Sprint w/ Fins` |
| Interval | `@ :ss` or `@ m:ss` | `@ :45`, `@ 1:40` |
| Weight | `@ number lb` | `@ 135 lb` |
| Rest | `, time rest` | `, 90 sec rest`, `, 2 min rest` |
| Block | items joined with `+` | `3 × (10 Squats + 10 Push-Ups + 20 Lunges)` |
| Exercise names | fixed spelling and capitalization | `Squats`, `Push-Ups`, `Bench Press` |

## 7. Typed Numbers and Symbols

Prediction chips are shortcuts, but users are not limited to the preset options.

If a slot accepts a number, the user can type a custom value using the on-screen number pad or a computer keyboard.

Supported keyboard inputs include:

- digits
- `x`
- `@`
- Backspace

When a number is typed, the normal prediction chips for that slot are replaced with a chip containing the typed value.

Examples:

| Input | Result |
|---|---|
| `45` | `@ :45` |
| `90` | `90 sec rest` |
| `130` | `@ 1:30` |
| `140` after weight input | `@ 140 lb` |

For time input:

- one or two digits are treated as seconds
- three or four digits are treated as `m:ss`

For example:

- `45` → `:45`
- `130` → `1:30`
- `220` → `2:20`

A time with an invalid seconds value is not accepted.

For example:

`175`

would not become `1:75`.

### The x / @ Key

The same symbol key changes depending on the current stage.

When entering counts, it acts as `×`.

Once the user reaches an interval or weight slot, it becomes `@`.

For example, after:

`10 x 75 Free`

pressing `@` displays:

`10 x 75 Free @`

The app then only shows interval options.

| Keys entered | Line shows | Chips |
|---|---|---|
| `@` | `10 x 75 Free @` | `@ 1:10`, `@ 1:05`, `@ 1:15`, `@ 1:20` |
| `@ 2 2 0` | `10 x 75 Free @ 2:20` | `@ 2:20` |
| `@ 1 7 5` | `10 x 75 Free @ 175` | None |

Backspace first removes typed digits and then removes the `@`.

## 8. Stages

The app uses stages to keep track of which part of the workout is currently being entered.

The stage names are mainly used internally and are also displayed in the development version of the interface.

| Stage | Meaning |
|---|---|
| S0 | Start of a new workout line |
| S1 | First number entered |
| S2 | `n x` entered |
| SW1 | Swim distance completed, waiting for stroke |
| SW2 | Stroke completed |
| SW3 | Effort completed |
| SW4 | Equipment completed |
| GY1 | Gym sets and reps completed |
| GY2 | Exercise completed |
| GY3 | Weight completed |
| BL1 | Start of a block item |
| BL2 | Block item number entered |
| BL3 | Main block item completed |
| BL4 | Block closed, waiting for rest or Done |

### Stage Transitions

| Stage | Chips shown | Next |
|---|---|---|
| S0 | Number pad, swim reps/distances, or gym sets | S1 or SW1 |
| S1 | Set, single-item, or block options | S2, SW1, SW2, GY1, GY2, or BL1 |
| S2 | Swim distance or gym reps | SW1, SW2, GY1, GY2, or BL1 |
| SW1 | Stroke | SW2 |
| SW2 | Effort, Equipment, Interval, Rest, Done | SW3, SW4, or commit |
| SW3 | Equipment, Interval, Rest, Done | SW4 or commit |
| SW4 | Interval, Rest, Done | commit |
| GY1 | Exercise | GY2 |
| GY2 | Weight, Rest, Done | GY3 or commit |
| GY3 | Rest, Done | commit |
| BL1 | Start block item | BL2 |
| BL2 | Complete block item | BL3 |
| BL3 | Modifiers, Add, Finish Block | BL1, BL3, or BL4 |
| BL4 | Rest or Done | commit |

`Finish Block` is only shown once the block contains at least two items.

### Ending a Line

A `Done` chip appears whenever all remaining workout parts are optional.

If the user fills the final possible slot, such as interval or rest, the workout line is automatically added without requiring another tap.

Once a line is completed, a new line begins at `S0`.

## 9. Backspace and Reset

Backspace works by workout component rather than character.

For example, if the current line is:

`8 x 50 Free @ :45`

Backspace removes the interval first, then the stroke, distance, and so on as the user continues pressing it.

Inside a block, Backspace also moves backward through the block structure.

On an empty line, Backspace removes the previous completed workout line.

`Reset` clears the entire workout.

## 10. Development Test Workouts

These workouts were used while developing and testing the grammar.

| # | Sport | Workout |
|---|---|---|
| 1 | Swim | `8 x 50 Free @ :45` |
| 2 | Swim | `4 x 100 IM @ 1:40` |
| 3 | Swim | `6 x 25 Fly @ :30` |
| 4 | Swim | `4 x 50 Kick, 15 sec rest` |
| 5 | Swim | `3 × (100 Free + 50 Kick + 25 Free Sprint)` |
| 6 | Gym | `4 x 8 Bench Press @ 135 lb` |
| 7 | Gym | `3 x 10 Squats` |
| 8 | Gym | `3 x 12 Shoulder Press @ 20 lb` |
| 9 | Gym | `4 x 5 Deadlift @ 185 lb, 2 min rest` |
| 10 | Gym | `3 × (10 Squats + 10 Push-Ups + 20 Lunges)` |

These cover normal lines, optional values, repeated blocks, weights, intervals, and rest periods.

## 11. Prediction Ranking

The predictions are rule-based.

The app looks at the current workout and changes the order of the prediction chips based on that context.

It generally does not remove lower-ranked options. They stay available later in the row.

The detailed rules are documented in:

[prediction-rules.md](prediction-rules.md)

### Swimming

Swimming predictions use information such as:

- repetitions
- distance
- stroke
- effort
- equipment

For example:

- repetitions affect which distances appear first
- distance affects stroke ranking
- distance and stroke affect effort suggestions
- stroke affects equipment suggestions
- distance, stroke, effort, and equipment are used to estimate interval
- distance and effort affect rest

The estimated interval uses:

`distance × 0.9 sec/yd × stroke factor × effort factor × equipment factor`

The result is then rounded to a pace-clock-friendly value.

### Gym

Gym predictions use:

- sets
- reps
- exercise
- earlier exercises in the same block

For example:

- sets affect rep suggestions
- reps affect exercise ranking
- exercise and reps affect weight suggestions
- exercise and reps determine rest recommendations

Inside a repeated block, exercises that have already been used are moved later in the prediction list so the user sees other options first.

## 12. Future Work

There are several ways this system could be expanded.

### Unit Options

The current version uses yards for swimming and pounds for gym weights.

A future version could include a workout-level toggle that allows users to switch between units such as:

- yards and meters
- pounds and kilograms

Existing workout lines could also be converted when the setting changes.

### More Sports

The current tab system could be expanded beyond Swim and Gym.

Possible future sports include:

- running
- cycling

Each sport would have its own workout grammar and prediction rules.

### Custom Text Entry

A future version could allow users to enter exercise names, strokes, or drills that are not already included in the prediction lists.

For example, a `Custom...` option could open the normal device keyboard and allow the user to add a new exercise.

### Saved Custom Values

Custom values that a user enters frequently could be saved and suggested again later.

For example, if a swimmer often types:

`@ 1:15`

for a certain distance, that value could eventually appear as a normal prediction chip.

The same idea could apply to:

- intervals
- rest times
- weights
- exercises
- strokes or drills

### LLM-Based Prediction

The current system uses hand-written ranking rules.

A future version could use a large language model or another learned model to rank the available predictions.

This could allow the system to use more context than the current rules, such as:

- earlier lines in the workout
- whether the user is entering a warm-up, main set, or cool-down
- workouts the user has entered in the past
- a description of the planned workout

The workout grammar could still decide which type of component comes next and which options are valid. The model would only change their order.

The rule-based version could also remain as a fallback if the model is unavailable.
