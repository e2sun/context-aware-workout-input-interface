# Context-Aware Workout Input Interface

A phone-sized React web app for entering structured workouts quickly. Instead
of typing a line such as `8 x 50 Free @ :45` or
`3 × (10 Squats + 10 Push-Ups + 20 Lunges)` on a mobile keyboard, the user taps
a number and then picks from a strip of suggestion chips. The chips change with
each step, and they are ordered by what is most likely given what has already
been entered.

The predictions are rule-based. The app tracks which part of the workout line
is being entered (a small state machine) and uses fixed tables to choose and
order the next suggestions. It does not use machine learning.

CSE 518 course project.

## Features

- **Two sports**, chosen with a tab:
  - **Swim:** `[Reps x] Distance Stroke [Effort] [Equipment] [Interval | Rest]`,
    e.g. `8 x 50 Free Sprint w/ Fins @ :45`
  - **Gym:** `[Sets x] Reps Exercise [Weight] [Rest]`,
    e.g. `4 x 8 Bench Press @ 135 lb, 2 min rest`
- **Multi-part blocks:** `3 × (100 Free + 50 Kick + 25 Free Sprint)`. The user
  never types brackets or `+` signs.
- **Context-aware ranking:** for example, the stroke chips depend on the
  distance, the interval chips are estimated from distance, stroke, effort and
  equipment, and the weight chips depend on the exercise and reps. Ranking only
  reorders chips and never hides one.
- **Typed values:** a number pad (or a computer keyboard: digits, `x`, `@`,
  Backspace) can enter any value that has no chip, such as an interval of `@ 2:20`.
- **Backspace removes a whole slot** (the stroke, the interval and so on), not
  one character at a time.

## Running it

Requires Node.js 20.19+ or 22.12+.

```sh
npm install
npm run dev      # open the printed http://localhost:5173 URL
npm test         # run the unit tests (Vitest)
npm run build    # production build into dist/
```

To get the phone view in a desktop browser, use DevTools device mode (e.g.
iPhone 14).

## Code structure

```
.
├── index.html                  Vite entry page (mounts #root)
├── vite.config.js              Vite + React plugin config
├── package.json
├── docs/
│   ├── project-description.md  Project goal, interface and evaluation plan
│   ├── grammar.md              Full spec: slots, chip lists, formatting, stages
│   └── prediction-rules.md     Every ranking rule, in plain language
└── src/
    ├── main.jsx                React entry point
    ├── App.jsx                 Top-level screen; wires state, grammar and UI
    ├── App.css                 Phone-sized layout and styles
    ├── state/
    │   └── workoutReducer.js   Workout state and the actions that change it
    ├── components/             Presentational React components
    │   ├── SportTabs.jsx       Swim / Gym tabs
    │   ├── WorkoutDisplay.jsx  Finished lines, current line, current stage
    │   ├── PredictionStrip.jsx Rows of suggestion chips
    │   └── NumberPad.jsx       0–9, × / @ key, Backspace
    └── grammar/                All workout logic (no React)
        ├── index.js            Registry of sport grammars
        ├── swim.js             Swim grammar: stages, suggestions, input handling
        ├── gym.js              Gym grammar: same interface as swim.js
        ├── block.js            Multi-part blocks, shared by both sports
        ├── swimVocab.js        Swim chip lists and their ranking tables
        ├── gymVocab.js         Gym chip lists and their ranking tables
        ├── rank.js             Generic ranking helpers
        ├── number.js           Typed numbers and times
        ├── format.js           Interval and rest text formatting
        └── *.test.js           Unit tests
```

### How the pieces fit together

```
 key press / chip tap
         │
         ▼
 App.jsx ── dispatch(action) ──▶ workoutReducer.js
    ▲                                  │ hands the action to the active sport
    │                                  ▼
    │                         grammar/swim.js or gym.js
    │                            (block.js, *Vocab.js, rank.js, ...)
    │                                  │ returns the new entry
    └────── re-render: line text, stage, chips, enabled keys ◀┘
```

The logic is kept separate from the UI. Everything about workouts is in
`src/grammar/`, which does not import React. The components only display what
the grammar returns and report taps back to it.

**State (`state/workoutReducer.js`).** The state is
`{ sport, lines, current }`: the sport, the finished lines (as text), and the
line being entered (`current`, an object with one field per slot, such as
`reps`, `distance` and `stroke`). The reducer handles the actions `chip`,
`digit`, `times`, `at`, `delete`, `reset` and `sport`. It passes each one to the
active sport's grammar, so the reducer itself has no sport-specific rules.

**Sport grammars (`grammar/swim.js`, `grammar/gym.js`).** Each sport exports
the same set of functions, so the reducer and `App.jsx` can use either one
without knowing which it is:

| Function | Purpose |
|---|---|
| `emptyEntry()` | A blank line |
| `getStage(entry)` | Current stage id and prompt (e.g. `SW2`, "Effort, equipment, interval or rest") |
| `getSuggestions(entry)` | Chip rows for this stage, already ranked |
| `acceptsDigits` / `typeDigit` | Number pad input |
| `acceptsTimes` / `typeTimes` | The × key |
| `acceptsAt` / `typeAt` | The @ key (interval or weight) |
| `deleteLast(entry)` | Backspace: remove the last filled slot |
| `isEmpty(entry)`, `format(entry)` | Emptiness check and display text |

A chip is `{ label, patch, commit? }`. Tapping it merges `patch` into the
current line. If `commit` is set, the line is added to the workout and a new
line starts. New sports can be added by writing another grammar with the same
functions and registering it in `grammar/index.js`.

**Stages.** The stage names (`S0`–`S2` for the start of a line, `SW1`–`SW4` for
swim, `GY1`–`GY3` for gym and `BL1`–`BL4` for blocks) match the transition
table in [docs/grammar.md](docs/grammar.md#6-stages-and-transitions). The app
shows the current stage under the workout so that the state machine can be
seen while using it.

**Blocks (`grammar/block.js`).** Blocks work the same way in both sports. Each
sport passes in a small config that describes how to enter one item (its empty
item, stages, suggestions and formatting). `block.js` handles the rest: the
`n × (` rounds chip, `+ Add`, `Finish Block`, the block rest, and Backspace
inside a block.

**Prediction ranking (`grammar/*Vocab.js`, `grammar/rank.js`).** Each slot
has a function such as `strokesFor(distance)`, `intervalsFor(set)` or
`weightsFor({ exercise, reps })` that looks up a ranking table and returns the
full chip list in its new order. `rank.js` provides the helpers these
functions use:
- `rankFirst`: moves the preferred values to the front
- `closestFirst`: sorts numbers by how close they are to an estimate
- `inBand`: looks up a range table, e.g. "distance 51–150 → this order"

To change a prediction, edit its table. All the rules are written out in
[docs/prediction-rules.md](docs/prediction-rules.md).

**Typed input (`grammar/number.js`).** The number pad builds one number at a
time. That number replaces the preset chips for the current slot with a single
chip for the typed value. Times are read as seconds for up to two digits and as
`m:ss` for three or four (`45` → `:45`, `130` → `1:30`).

### Tests

The tests in `src/grammar/*.test.js` (Vitest, 204 tests) cover the grammar
directly, without rendering any UI:

- `swim.test.js` and `gym.test.js`: stage transitions, formatting, blocks,
  Backspace, and the × / @ keys
- `predictions.test.js`: the ranking rules in `docs/prediction-rules.md`
- `number.test.js`: parsing typed numbers and times

## Documentation

- [docs/project-description.md](docs/project-description.md): the project goal
  and how it will be evaluated (entry time, number of taps and errors compared
  with a standard mobile keyboard)
- [docs/grammar.md](docs/grammar.md): the full input grammar, including chip
  lists, output formatting and the stage/transition table
- [docs/prediction-rules.md](docs/prediction-rules.md): every ranking rule
