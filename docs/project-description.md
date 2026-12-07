# Context-Aware Workout Input Interface
### A high-level overview of the project, how the interface works, how it was evaluated, and possible future improvements.

## Overview

This project is a mobile-style web app for entering structured workouts more efficiently.

Workout notation can be annoying to type on a normal phone keyboard because it often mixes numbers, words, symbols, times, weights, and repeated groups. For example, a swim set might look like:

`8 x 50 Free @ :45`

and a gym circuit might look like:

`3 x (10 Squats + 10 Push-Ups + 20 Lunges)`

Instead of making the user type every part manually, the app looks at what has already been entered and suggests what is most likely to come next.

## Interface

The app is built with React and is designed to look like a phone-sized interface.

At the top of the screen, the user can see the workout they are currently building. Under that is a prediction strip that updates as the workout changes, followed by a number pad for entering custom values.

For example, if the user enters `8`, the app may suggest:

`8 x 50`, `8 x 100`, `8 x 25`, and `8 x 200`

After choosing `8 x 50`, the suggestions change to strokes such as:

`Free`, `Kick`, `Back`, `Breast`, and `Fly`

After a stroke is selected, the app can then suggest effort, equipment, interval, or rest options such as:

`@ :45`, `@ :40`, or `@ :50`

The user can tap these suggestions instead of typing the entire workout. If the value they want is not shown, they can still type it manually using the number pad.

## Supported Workouts

The app currently supports two workout types: swimming and gym.

Swimming workouts follow a general structure like:

`[Reps x] Distance Stroke [Effort] [Equipment] [Interval | Rest]`

For example:

`8 x 50 Free Sprint w/ Fins @ :45`

Gym workouts follow:

`[Sets x] Reps Exercise [Weight] [Rest]`

For example:

`4 x 8 Bench Press @ 135 lb, 2 min rest`

The app also supports repeated workout blocks, such as:

`3 x (10 Squats + 10 Push-Ups + 20 Lunges)`

This allows the user to build repeated sets without manually typing the parentheses, plus signs, or repeated structure.

## Prediction Approach

The current version uses rule-based predictions instead of machine learning.

The app keeps track of what part of the workout the user is currently entering and uses that information to decide what should be suggested next.

For example:

- after entering a swimming distance, the app suggests strokes
- after choosing a stroke, it can suggest effort, equipment, interval, or rest
- after choosing a gym exercise, it can suggest weights and rest times

The suggestions are also ranked using the rest of the workout as context.

For swimming, the number of repetitions can affect which distances are shown first, while distance can affect stroke ranking. Interval suggestions can depend on distance, stroke, effort, and equipment.

For gym workouts, the number of repetitions can affect exercise suggestions, and the selected exercise and reps can affect suggested weights and rest times.

Less likely suggestions are usually still available. They are just moved later in the prediction list instead of being removed.

The full workout grammar is described in [grammar.md](grammar.md), and the prediction rules are listed in [prediction-rules.md](prediction-rules.md).

## Evaluation

The prototype was evaluated in three different ways.

First, I conducted a small within-subjects usability evaluation with four participants. Each participant entered the same swimming workout using both the context-aware interface and a standard mobile keyboard. I measured completion time and also collected comments about their experience.

The standard keyboard was faster on average in this first-use evaluation. However, participants also mentioned that the new interface required some practice before the interaction became familiar.

I also used a simplified GOMS/KLM analysis to compare the amount of physical input required by each method. For the selected workout, the context-aware interface required about 36 physical actions compared with about 157 for the standard keyboard.

Finally, I reviewed the interface using Nielsen's usability heuristics. This helped identify both strengths and issues in the current design, including recognition rather than recall, user control, consistency, and the fact that changing prediction positions may make the interface harder to learn at first.

## Future Work

There are several ways the project could be expanded.

One option would be to replace or supplement the current rule-based prediction system with a learned model or LLM so that the app could handle a wider range of workout patterns.

The app could also learn from a user's past workouts so that frequently used sets, exercises, weights, or intervals appear earlier in the prediction list.

Additional sports such as running and cycling could also be added using their own workout grammars.

Future versions could also include a unit toggle so users can switch between measurements such as yards and meters depending on the workout.

Another improvement would be support for custom exercise names, drills, or other text that is not already included in the app's vocabulary.

A larger and longer-term user study could also help determine whether people become faster with the interface after using it more regularly.
