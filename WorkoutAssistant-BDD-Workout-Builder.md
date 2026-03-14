# Workout Builder

Auto-generated from executable BDD scenarios for Workout Assistant.

Source: `src/__tests__/bdd/workout_builder.feature`

## User intent
- As a user
- I want to define workouts with named exercises and training goals
- So that the app can guide me with the correct protocol automatically

## Scenarios

### Maps to: FR-1.1, FR-1.2, FR-1.3, FR-1.4, FR-1.5, FR-1.6

#### 1. Scenario: Create a new workout with multiple exercises
- **When** the user taps "New Workout"
- **And** the user enters the workout name "Upper Body A"
- **And** the user adds exercise "Dumbbell Bench Press" with goal "Strength" for 4 sets of 5 reps at 80 kg
- **And** the user adds exercise "Incline Row" with goal "Hypertrophy" for 3 sets of 10 reps at 30 kg
- **And** the user adds exercise "Leg Press" with goal "Muscular Endurance" for 3 sets of 20 reps at 60 kg
- **And** the user taps "Save Workout"
- **Then** the workout "Upper Body A" appears in the workout list
- **And** it contains 3 exercises in the defined order
- **And** each exercise shows its current working weight

#### 2. Scenario: Training goal is required for each exercise
- **When** the user taps "New Workout"
- **And** the user enters the workout name "Incomplete Workout"
- **And** the user adds exercise "Squat" without selecting a training goal
- **And** the user taps "Save Workout"
- **Then** a validation message is shown: "Please select a training goal for each exercise"
- **And** the workout is not saved

#### 3. Scenario: All three training goals are available
- **When** the user taps "New Workout"
- **And** the user taps "Add Exercise"
- **And** the user opens the training goal selector
- **Then** the following goals are available:

| goal |
| --- |
| Strength |
| Hypertrophy |
| Muscular Endurance |

#### 4. Scenario: Reorder exercises within a workout
- **Given** the user has a saved workout with exercises in order:

| position | exercise |
| --- | --- |
| 1 | Squat |
| 2 | Row |
| 3 | Press |

- **When** the user opens the workout for editing
- **And** the user drags exercise "Press" above exercise "Squat"
- **And** the user taps "Save Workout"
- **Then** the exercise order is:

| position | exercise |
| --- | --- |
| 1 | Press |
| 2 | Squat |
| 3 | Row |

#### 5. Scenario: Workout persists after app restart
- **Given** the user has saved a workout "Lower Body A"
- **When** the app is closed and relaunched
- **Then** the workout "Lower Body A" is visible in the workout list
- **And** all exercises and their goals are intact

#### 6. Scenario: Duplicate an existing workout
- **Given** the user has a saved workout "Upper Body A" with 3 exercises
- **When** the user long-presses "Upper Body A"
- **And** selects "Duplicate"
- **Then** a new workout "Upper Body A (Copy)" is created
- **And** it contains the same 3 exercises with the same goals
- **And** the original workout is unchanged

[Back to BDD index](WorkoutAssistant-BDD)
