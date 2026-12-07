# Workout Grammar (v1)

This file is the spec for the prediction logic. Each stage in the transition
table (section 6) corresponds to one state in the app, and each chip list is
the set of suggestions shown in the prediction strip at that stage. Chip lists
in sections 2–6 say which chips exist; section 8 says what order they appear in.

## 1. Workout-level settings

| Setting | Values | Notes |
|---|---|---|
| Sport tab | **Swim**, **Gym** | Selected first, before any entry. One sport per workout. |
| Pool unit | yd | Fixed in v1 (see Future steps) |
| Weight unit | lb | Fixed in v1 (see Future steps) |

## 2. Slot vocabulary

### Swim set

`[Reps x] Distance Stroke [Effort] [Equipment] [Interval | Rest]`

Without reps the line is a single swim, e.g. `100 Free`: tap a distance chip
(100–500 yd), or type a multiple of 25 and tap `n Stroke`.

| Slot | Required? | Suggestion chips | Custom entry | Display |
|---|---|---|---|---|
| Reps | Yes | 1, 2, 3, 4, 6, 8, 10, 12, 16 | Number pad | `8 x` |
| Distance | Yes | 25, 50, 100, 200 | Number pad (multiples of 25) | `8 x 50` |
| Stroke / Type | Yes | Free, Back, Breast, Fly, IM, Kick, Pull, Drill, Choice | None (see section 9) | `8 x 50 Free` |
| Effort | Optional | Easy, Moderate, Fast, Sprint, Build, Descend | None (see section 9) | `8 x 50 Free Sprint` |
| Equipment | Optional | Fins, Paddles, Snorkel, Pull Buoy, Kickboard | None | `8 x 50 Free w/ Fins` |
| Interval **or** Rest | Optional (one, not both) | Interval: by distance (section 3). Rest: 10, 15, 20, 30 sec | Time pad | `@ :45` / `, 15 sec rest` |

### Gym set

`[Sets x] Reps Exercise [Weight] [Rest]`

Without sets the line is a single set, e.g. `20 Push-Ups`: type `n` and tap
`n Exercise`.

| Slot | Required? | Suggestion chips | Custom entry | Display |
|---|---|---|---|---|
| Sets | Yes | 2, 3, 4, 5 | Number pad | `4 x` |
| Reps | Yes | 5, 8, 10, 12 (block items: 5, 8, 10, 12, 15, 20) | Number pad | `4 x 8` |
| Exercise | Yes | Bench Press, Squats, Deadlift, Shoulder Press, Push-Ups, Lunges, Pull-Ups, Rows, Bicep Curls, Sit-Ups | None (see section 9) | `4 x 8 Bench Press` |
| Weight | Optional | By exercise (section 4) | Number pad | `@ 135 lb` |
| Rest | Optional | 30 sec, 60 sec, 90 sec, 2 min, 3 min | Time pad | `, 2 min rest` |

### Block (circuit)

`Rounds × ( Item + Item [+ Item ...] ) [Rest]`

| Slot | Required? | Suggestion chips | Display |
|---|---|---|---|
| Swim item | 2 or more | Number → `n x 25/50/100/200` → Stroke, **or** a single swim: distance chip (100–500 yd) → Stroke, or typed `n` (multiple of 25) → `n Stroke`; then [Effort] → [Equipment] → [Interval] | `8 x 25 Free w/ Fins @ :30`, `100 Free` |
| Gym item | 2 or more | Reps (5, 8, 10, 12, 15, 20) → Exercise → [Weight] | `10 Squats`, `10 Squats @ 95 lb` |
| Separator | Automatic | Swim: `+ Add` · Gym: `+ Add Exercise` · both: `Finish Block` | ` + `, `)` |
| Rounds | Yes, entered first | The line's first number (2–20), tapped or typed, then the `n × (` chip | `3 × (` |
| Block rest | Optional | Same rest chips as the sport | `, 1 min rest` |

Rules:
- A block is entered as written, rounds first: after a first number `n`
  (2–20), typed or tapped, with or without ×, the `n × (` chip opens a block
  that repeats `n` times. There is no separate Start Block chip, so there is
  one way to enter a block.
- Items may carry equipment and an interval (swim) or weight (gym); rest is
  block-level only.
- Item modifiers are filled in display order: once a swim item has equipment,
  Effort is no longer offered for it, and once it has an interval, neither is.
- Blocks cannot be nested.

## 3. Swim interval chips by distance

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

The estimated interval (section 8) is added when it isn't already a chip, e.g.
`@ 2:05` for `4 x 100 Drill`. A distance with no row, such as a typed `125`,
gets the estimate and one step either side.

## 4. Gym weight chips by exercise

| Exercise | Weight chips (lb) |
|---|---|
| Bench Press | 95, 115, 135, 155, 185 |
| Squats | 95, 135, 185, 225 |
| Deadlift | 135, 185, 225, 275 |
| Shoulder Press | 15, 20, 25, 30, 45 |
| Rows, Bicep Curls | 15, 20, 25, 30 |
| Push-Ups, Pull-Ups, Lunges, Sit-Ups | None (bodyweight) — skip to Rest / Done |

## 5. Formatting rules

Both the chip interface and the keyboard baseline must produce this exact text
so entries can be compared for errors.

| Element | Rule | Example |
|---|---|---|
| Multiply sign | Lowercase `x`, spaces on both sides; blocks use `×` for rounds | `8 x 50`, `3 × (` |
| Effort | Follows stroke, one space | `50 Free Sprint` |
| Equipment | Follows effort; `w/ ` + name | `50 Free Sprint w/ Fins` |
| Interval | `@ ` + `:ss` under 1 min, `m:ss` otherwise | `@ :45`, `@ 1:40` |
| Weight | `@ ` + number + ` lb` | `@ 135 lb` |
| Rest | `, ` + time + ` rest`; `N sec` under 2 min, `N min` otherwise | `, 90 sec rest`, `, 2 min rest` |
| Block | `R × (` + items joined by ` + ` + `)` | `3 × (10 Squats + 10 Push-Ups + 20 Lunges)` |
| Exercise names | One fixed spelling, title case, bodyweight moves plural | `Squats`, `Push-Ups`, `Bench Press` |

## 6. Stages and transitions

**Typed numbers:** chips are predictions, not the only choices. Wherever a
slot takes a number, the number pad (or a computer keyboard: digits, `x`, `@`,
Backspace) builds a value and the chips for that slot are replaced by one chip
for it, which the user taps to confirm what the number means:

| Slot | Typed | Chip |
|---|---|---|
| Interval / rest time | Up to 2 digits = seconds, 3–4 digits = m:ss (`45`, `90`, `130`) | `@ 1:30`, `90 sec rest` |
| Weight | Pounds | `@ 140 lb` |
| Distance / reps after **×** | Any number | the next slot's chips (stroke / exercise) |

A time whose seconds part is 60 or more (e.g. `175`) gets no time chip.
Backspace removes typed digits before any slot.

**The × / @ key:** the keypad's symbol key is **×** while a count is being
entered (S1, S2, BL2) and becomes **@** once the slot written with `@` is open:
swim after the stroke until the interval is set, gym after the exercise until
the weight is set, in lines and block items alike. Pressing @ shows ` @` in the
line, hides every other chip row, and shows the typed digits as that value
(`@ 2:20`, `@ 140 lb`). Only the presets for that slot are shown, replaced by
the typed value's chip; tapping either fills the slot as usual. Backspace
removes typed digits, then the @. Typing without @ keeps the behaviour above,
where a swim time can still become an interval or a rest.

| Keys after `10 x 75 Free` | Line shows | Chips |
|---|---|---|
| @ | `10 x 75 Free @` | `@ 1:10`, `@ 1:05`, `@ 1:15`, `@ 1:20` |
| @ 2 2 0 | `10 x 75 Free @ 2:20` | `@ 2:20` |
| @ 1 7 5 | `10 x 75 Free @ 175` | None (not a valid time) |


**Ending a line:** a **Done** chip is shown whenever the remaining slots are
all optional. When the user fills the *last* possible slot (swim interval/rest,
gym rest, block rest), the line is committed automatically — no extra tap.

| # | Stage | Chips shown | Tap → next stage |
|---|---|---|---|
| S0 | Line start | Number pad · Swim: reps, distance (`100 yd` …) · Gym: sets | Number `n` → S1 · Swim distance → SW1 |
| S1 | Number entered | **Swim:** `n x 25/50/100/200`, `n Stroke` (single swim, when `n` is a multiple of 25) · **Gym:** `n x 5/8/10/12`, `n Exercise` (single set) · both: `n × (` (when `n` is 2–20) · **×** key | `n x d` → SW1 / GY1 · single → SW2 / GY2 · × → S2 · `n × (` → BL1 |
| S2 | `n x` typed | Swim: distance chips, or type a distance → Stroke · Gym: reps chips, or type reps → Exercise · `n × (` | → SW1 / SW2 · GY1 / GY2 · `n × (` → BL1 |
| SW1 | Reps x distance done | Stroke / Type | → SW2 |
| SW2 | Stroke done | Effort, Equipment, Interval (by distance), Rest, **Done** | Effort → SW3 · Equipment → SW4 · Interval/Rest → commit · Done → commit |
| SW3 | Effort done | Equipment, Interval (by distance), Rest, **Done** | Equipment → SW4 · Interval/Rest → commit · Done → commit |
| SW4 | Equipment done | Interval (by distance), Rest, **Done** | Interval/Rest → commit · Done → commit |
| GY1 | Sets x reps done | Exercise | → GY2 |
| GY2 | Exercise done | Weight (by exercise), Rest, **Done** | Weight → GY3 · Rest → commit · Done → commit |
| GY3 | Weight done | Rest, **Done** | Rest → commit · Done → commit |
| BL1 | Block item start | Swim: reps chips, distance chips (`100 yd` …) · Gym: reps chips · or number pad | → BL2 |
| BL2 | Item number done | Swim: `n x d`, `n Stroke`, then Stroke · Gym: `r Exercise` | → BL3 |
| BL3 | Item core done | Swim: Effort, Equipment, Interval · Gym: Weight · plus `+ Add`, `Finish Block`* | Modifier → BL3 (that modifier removed) · `+ Add` → BL1 · Finish → BL4 |
| BL4 | Block closed | Rest, **Done** | Rest → commit · Done → commit |

\* `Finish Block` appears only once the block has 2 or more items.

Backspace inside a block steps back one slot: BL4 → BL3, BL3 removes the
item's last modifier and then its core slots one at a time (→ BL2 → BL1,
numbers one digit at a time), an empty item is removed (→ previous item's
BL3), and deleting the empty block returns to `n x` (S2), so the rounds can
still become a normal set.

Commit → the line is added to the workout and the next line starts at S0.

Always available: **Backspace** (removes the last slot, not the last
character; on an empty line it removes the last committed line) and **Reset**
(clears the workout).

## 7. Development test workouts

| # | Sport | Workout | Stage path |
|---|---|---|---|
| 1 | Swim | `8 x 50 Free @ :45` | S1 → SW1 → SW2 → commit |
| 2 | Swim | `4 x 100 IM @ 1:40` | S1 → SW1 → SW2 → commit |
| 3 | Swim | `6 x 25 Fly @ :30` | S1 → SW1 → SW2 → commit |
| 4 | Swim | `4 x 50 Kick, 15 sec rest` | S1 → SW1 → SW2 → commit |
| 5 | Swim | `3 × (100 Free + 50 Kick + 25 Free Sprint)` | S1 → `3 × (` → (BL1 → BL2 → BL3) x3 → BL4 → Done |
| 6 | Gym | `4 x 8 Bench Press @ 135 lb` | S1 → GY1 → GY2 → GY3 → Done |
| 7 | Gym | `3 x 10 Squats` | S1 → GY1 → GY2 → Done |
| 8 | Gym | `3 x 12 Shoulder Press @ 20 lb` | S1 → GY1 → GY2 → GY3 → Done |
| 9 | Gym | `4 x 5 Deadlift @ 185 lb, 2 min rest` | S1 → GY1 → GY2 → GY3 → commit |
| 10 | Gym | `3 × (10 Squats + 10 Push-Ups + 20 Lunges)` | S1 → `3 × (` → (BL1 → BL2 → BL3) x3 → BL4 → Done |

## 8. Prediction ranking

Ranking is rule-based and uses only the line or block being entered. It reorders
chips and never removes one, so a low-ranked chip is still on its row, further
along. The tables and `*For()` functions live in `src/grammar/swimVocab.js` and
`src/grammar/gymVocab.js`; the generic helpers are in `src/grammar/rank.js`.

### Swim

| Slot | Context | Rule |
|---|---|---|
| Reps | None | 4, 8, 6, 10, 2, 3, 12, 16, 1 |
| Distance | Reps | ≤ 2: 200 first · ≤ 4: 100 · ≤ 8: 50 · more: 25 |
| Stroke | Distance | Free first. Kick next up to 50, IM next up to 150, Pull next beyond. IM last up to 50, Fly last beyond 50 |
| Effort | Distance, stroke | ≤ 50: Fast · ≤ 150: Moderate · longer: Moderate, Build. Drill and Choice: Easy, Moderate first |
| Equipment | Stroke | Free: Paddles, Fins, Snorkel · Back: Fins, Paddles · Breast: Snorkel, Paddles, Pull Buoy, Kickboard · Kick: Kickboard, Fins · Pull: Pull Buoy, Paddles, Snorkel · Drill: Fins, Snorkel · others: Fins, Paddles, Snorkel, Pull Buoy, Kickboard |
| Interval | Distance, stroke, effort, equipment | Closest to the estimate first (below) |
| Rest | Distance, effort | ≤ 100: 15 sec · ≤ 200: 20 sec · longer: 30 sec. Sprint: 30 sec |
| Block rest | Whole round | The Rest rule, using the yards in one round; any Sprint item uses the Sprint order |

Estimated interval = distance × 0.9 sec/yd × stroke factor × effort factor × equipment factor,
rounded to 5 sec (up to 100 yd), 15 sec (up to 200 yd) or 30 sec (longer).

| Stroke | Free, Pull | Back, Choice | IM | Breast | Fly | Kick | Drill |
|---|---|---|---|---|---|---|---|
| Factor | 1 | 1.1 | 1.15 | 1.2 | 1.25 | 1.35 | 1.4 |

| Effort | Moderate | Fast, Build | Easy, Descend | Sprint |
|---|---|---|---|---|
| Factor | 1 | 1.05 | 1.1 | 1.25 |

Effort factors scale the send-off, not swim speed: a sprint set leaves more recovery.

| Equipment | Paddles | Fins | Anything else |
|---|---|---|---|
| Factor | 0.95 | 0.9 | 1 |

### Gym

Reps are entered before the exercise, so they rank the exercise instead of the
other way round.

| Slot | Context | Rule |
|---|---|---|
| Sets | None | 3, 4, 5, 2 |
| Reps | Sets | ≤ 3: 10 first · 4: 8 · 5: 5 · more: 10 |
| Block reps | None | 10, 12, 15, 8, 20, 5 |
| Exercise | Reps, earlier block items | ≤ 6: heavy lifts · ≤ 12: Bench Press, Squats · more: bodyweight. Exercises already in the block go last |
| Weight | Exercise, reps | Closest to a point between the lightest and heaviest preset: 75% up at ≤ 5 reps, 50% at ≤ 10, 25% above |
| Rest | Exercise, reps | Rest tier below |
| Block rest | All items | The most demanding item's tier |

| Tier | Exercises | First chips |
|---|---|---|
| 0 | Bicep Curls, Push-Ups, Sit-Ups | 60 sec, 30 sec |
| 1 | Shoulder Press, Rows, Pull-Ups, Lunges | 90 sec, 60 sec |
| 2 | Squats, Bench Press | 2 min, 3 min |
| 3 | Deadlift | 3 min, 2 min |

≤ 5 reps moves an exercise up one tier and ≥ 15 reps moves it down one, within 0–3.

### Both sports

- **First number:** a swim number that is a multiple of 25 shows the `Single`
  row first. A gym number above 6 does the same, since it is unlikely to be sets.
- **Typed numbers:** a typed value replaces the ranked chips for that slot, as
  described in section 6, and its value is used as context for later slots.

## 9. Future steps

- **Unit options** — meters for swim distances and kg for weights, with a
  workout-level toggle and conversion of existing lines.
- **More sport tabs** — the tab design leaves room for sports beyond Swim and
  Gym (e.g. running, cycling), each with its own grammar.
- **Custom text entry** — a `Custom…` chip that opens the device keyboard for
  names not in the chip lists (e.g. a new exercise or stroke). Letters filter
  the existing chips; with no match the chip becomes `Add "<name>"`. Applies to
  single lines and block items alike. Also needed for the keyboard baseline
  (section 5).
- **Saved custom chips** — exercises, strokes and typed values (intervals,
  rests, weights) the user enters are saved and offered as regular chips next
  time, e.g. a typed `@ 1:15` joins that distance's interval chips.
- **LLM-based prediction** — replace the hand-written ranking tables
  (section 8) with a large language model that ranks the chips. The model
  could use context the rules ignore, such as earlier lines in the workout
  (e.g. a warm-up, then a main set, then a cool-down), the user's past
  workouts, and a typed description of the session. The grammar would still
  decide which slot comes next and which chips are valid, so the model only
  reorders them and every entry still follows the formatting rules
  (section 5). The current rules would remain as a fallback when the model is
  slow or unavailable, and the two could be compared on how often the chip the
  user taps is first in its row.
