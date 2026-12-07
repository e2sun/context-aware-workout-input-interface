# Context-Aware Workout Input Interface

## Overview

This project is a mobile-style web application that makes it faster and easier
to enter structured workouts. Structured workouts often contain a mix of
repetitions, distances, exercises, times, rest periods, weights, symbols, and
repeated groups. Typing these manually with a standard mobile keyboard can be
slow and repetitive. For example, a swimmer may want to enter
`8 x 50 Free @ :45`, while someone creating a gym workout may enter
`3 × (10 Squats + 10 Push-Ups + 20 Lunges)`. The interface understands the
structure of these workouts and predicts what the user is likely to enter next.

## Interface

The application is a phone-sized web interface built with React. At the top of
the screen, the user sees the workout they are currently creating. Below that
is a prediction strip that changes depending on the current state of the
workout, and below that a number pad. For example, if the user enters `8`, the
interface suggests `8 x 50`, `8 x 100`, `8 x 25`, and `8 x 200`. If the user
selects `8 x 50`, the suggestions change to strokes such as Free, Kick, Back,
Breast, or Fly. After a stroke is selected, the interface suggests effort,
equipment, interval, or rest options such as `@ :45`, `@ :40`, or `@ :50`. The
user taps these suggestions instead of typing the full workout manually. Any
number that is not offered as a suggestion can be typed on the number pad.

## Supported Workouts

The project supports two workout types, chosen with a tab: swimming and gym.
Swimming entries follow the structure repetitions, distance, stroke, and
optional effort, equipment, and interval or rest. Gym entries follow the
structure sets, repetitions, exercise, optional weight, and rest. The system
also supports multi-part workout blocks, such as
`3 × (10 Squats + 10 Push-Ups + 20 Lunges)`, so users do not need to type
symbols or repeat the same group multiple times.

## Prediction Approach

The system uses rule-based logic rather than machine learning. The program
keeps track of which stage of the workout line the user is entering and uses
that stage to decide which suggestions appear next. For example, after a
swimming distance is selected, the program suggests strokes, while after a gym
exercise is selected, it suggests weight or rest options. Within each row, the
suggestions are ordered by what is most likely given the rest of the line: the
stroke chips depend on the distance, the interval chips are estimated from the
distance, stroke, effort, and equipment, and the weight chips depend on the
exercise and number of reps.

The full grammar is defined in [grammar.md](grammar.md), and every ranking rule
is listed in [prediction-rules.md](prediction-rules.md). Replacing the
rule-based ranking with a large language model is listed as a future step in
[grammar.md](grammar.md#9-future-steps).

## Evaluation

The coding portion of the project is a working prototype of this
context-aware input technique. The next step is a user study that compares the
prototype with a standard mobile keyboard, to evaluate whether it reduces entry
time, number of taps, and errors while making workout creation easier for
users.
