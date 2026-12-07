# Context-Aware Workout Input Interface

This is my CSE 518 course project: a phone-sized React app for entering structured workouts more quickly.

Instead of typing everything manually on a mobile keyboard, the user can enter part of a workout and then choose from prediction chips that update based on what has already been entered.

For example, instead of fully typing:

`8 x 50 Free @ :45`

the user can enter `8`, choose `8 x 50`, choose `Free`, and then select an interval.

The app also supports more complicated workout structures such as:

`3 x (10 Squats + 10 Push-Ups + 20 Lunges)`

The predictions are rule-based, not generated using machine learning. The app keeps track of which part of the workout is currently being entered and uses predefined rules to decide which suggestions should appear first.

## Features

- **Swimming and Gym modes**
  - Swim format: `[Reps x] Distance Stroke [Effort] [Equipment] [Interval | Rest]`
  - Example: `8 x 50 Free Sprint w/ Fins @ :45`
  - Gym format: `[Sets x] Reps Exercise [Weight] [Rest]`
  - Example: `4 x 8 Bench Press @ 135 lb, 2 min rest`

- **Context-aware predictions**
  - Suggestions change depending on what has already been entered.
  - For example, swimming distance affects stroke suggestions, and stroke, effort, and equipment affect interval suggestions.
  - In gym mode, exercise and rep count affect suggested weights and rest times.

- **Repeated workout blocks**
  - Example: `3 x (100 Free + 50 Kick + 25 Free Sprint)`
  - The user does not need to manually type the parentheses or `+` signs.

- **Custom numeric values**
  - Users can type values that are not already shown as prediction chips.
  - This includes custom distances, intervals, weights, and repetition counts.

- **Keyboard support**
  - The app supports digits, `x`, `@`, and Backspace from a computer keyboard in addition to the on-screen number pad.

- **Slot-based Backspace**
  - Backspace removes the most recent workout component instead of deleting one character at a time.

## Running the Project

Requires Node.js 20.19+ or 22.12+.

```sh
npm install
npm run dev
npm test
npm run build
```

After running `npm run dev`, open the local URL shown in the terminal.

For the intended phone-sized layout on desktop, I usually use the browser DevTools device view.

## Project Structure

```text
.
├── index.html
├── vite.config.js
├── package.json
├── docs/
│   ├── project-description.md
│   ├── grammar.md
│   └── prediction-rules.md
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── App.css
    ├── state/
    │   └── workoutReducer.js
    ├── components/
    │   ├── SportTabs.jsx
    │   ├── WorkoutDisplay.jsx
    │   ├── PredictionStrip.jsx
    │   └── NumberPad.jsx
    └── grammar/
        ├── index.js
        ├── swim.js
        ├── gym.js
        ├── block.js
        ├── swimVocab.js
        ├── gymVocab.js
        ├── rank.js
        ├── number.js
        ├── format.js
        └── *.test.js
```

## How It Works

The UI and workout logic are kept separate.

`App.jsx` handles the main screen and sends user actions to `workoutReducer.js`. The reducer then passes those actions to the active sport grammar.

```text
key press / chip tap
        |
        v
App.jsx
        |
        v
workoutReducer.js
        |
        v
swim.js or gym.js
        |
        v
updated workout + new suggestions
```

Most workout-specific behavior is inside `src/grammar/`.

### State

The main state contains:

`{ sport, lines, current }`

- `sport` is either swim or gym
- `lines` contains finished workout lines
- `current` contains the workout line currently being entered

The reducer handles actions such as:

- `chip`
- `digit`
- `times`
- `at`
- `delete`
- `reset`
- `sport`

The reducer itself does not contain swim- or gym-specific prediction rules.

### Sport Grammars

`swim.js` and `gym.js` use the same general interface so the rest of the app can work with either sport.

Some of the main functions are:

| Function | Purpose |
|---|---|
| `emptyEntry()` | Creates a blank workout line |
| `getStage(entry)` | Determines the current input stage |
| `getSuggestions(entry)` | Returns the prediction chips |
| `typeDigit()` | Handles typed numbers |
| `typeTimes()` | Handles the `x` input |
| `typeAt()` | Handles `@` input |
| `deleteLast()` | Removes the last completed slot |
| `format(entry)` | Formats the workout for display |

A prediction chip contains a label and the values that should be added to the current workout when it is selected.

### Stages

The app uses stages to keep track of what type of workout component should come next.

Examples include:

- start of line
- distance
- stroke
- effort
- equipment
- interval
- rest
- block entry

The full list of stages and transitions is in:

`docs/grammar.md`

### Repeated Blocks

Repeated blocks are handled in `grammar/block.js`.

This is shared by both swimming and gym workouts.

It handles actions such as:

- starting a repeated block
- adding another item
- finishing the block
- choosing the number of rounds
- adding rest after the block

For example:

`3 x (100 Free + 8 x 25 Kick + 50 Free Sprint)`

### Prediction Ranking

Prediction rules are mainly stored in:

- `swimVocab.js`
- `gymVocab.js`
- `rank.js`

The app does not remove less likely predictions. Instead, it changes their order so that more likely choices appear earlier.

Examples include:

- swim repetitions affecting distance ranking
- distance affecting stroke ranking
- stroke, effort, and equipment affecting interval suggestions
- gym repetitions affecting exercise suggestions
- exercise and repetitions affecting weight suggestions

The full rule list is documented in:

`docs/prediction-rules.md`

### Typed Input

`grammar/number.js` handles values entered manually.

For example:

- `45` can become `:45`
- `130` can become `1:30`

Typed values can be used when the user wants something that is not already shown as a prediction chip.

## Tests

The project uses Vitest.

There are currently 204 tests covering the workout grammar and prediction logic.

The tests include:

- swim and gym stage transitions
- workout formatting
- repeated blocks
- Backspace behavior
- `x` and `@` input
- prediction ranking
- typed numbers and intervals

Run them with:

```sh
npm test
```

## Documentation

More detailed project documentation is available in:

- `docs/project-description.md` — project idea and evaluation plan
- `docs/grammar.md` — workout grammar, stages, formatting, and chip lists
- `docs/prediction-rules.md` — prediction and ranking rules
