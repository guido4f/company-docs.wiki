# Progression Engine — Weight Increase and Inactivity Deload

Auto-generated from executable BDD scenarios for Workout Assistant.

Source: `src/__tests__/bdd/progression_engine.feature`

## User intent
- As a user
- I want the app to tell me when to increase or decrease my weights
- So that I progress safely without guessing or stalling

## Scenarios

### ──────────────────────────────────────────────────

#### 1. Scenario Outline: Weight increase is recommended when all sets hit the top of the rep range
- **Given** the user has an exercise "<exercise>" with goal "<goal>" at <weight> kg
- **And** the exercise is classified as "<body_region>"
- **And** the user completes a session where every set hits <top_reps> reps
- **When** the progression engine evaluates the session
- **Then** a weight increase is recommended for "<exercise>"
- **And** the suggested new weight is <new_weight> kg
- **And** the target reps reset to <reset_reps>

**Examples**

| exercise | goal | weight | body_region | top_reps | new_weight | reset_reps |
| --- | --- | --- | --- | --- | --- | --- |
| Bench Press | Strength | 80 | upper | 5 | 82.5 | 3 |
| Squat | Strength | 100 | lower | 5 | 105 | 3 |
| Dumbbell Curl | Hypertrophy | 14 | upper | 12 | 15.25 | 8 |
| Leg Press | Hypertrophy | 120 | lower | 12 | 122.5 | 8 |
| Lateral Raise | Muscular Endurance | 8 | upper | 20 | 9 | 15 |
| Calf Raise | Muscular Endurance | 40 | lower | 20 | 42 | 15 |

#### 2. Scenario: No increase when not all sets hit the top of the rep range
- **Given** the user has an exercise "Bench Press" with goal "Strength" at 80 kg
- **And** the user completes a session with the following sets:

| set | reps |
| --- | --- |
| 1 | 5 |
| 2 | 5 |
| 3 | 4 |
| 4 | 3 |

- **When** the progression engine evaluates the session
- **Then** no weight increase is recommended for "Bench Press"
- **And** the weight remains at 80 kg

#### 3. Scenario: User accepts a weight increase recommendation
- **Given** the progression engine recommends increasing "Bench Press" from 80 kg to 82.5 kg
- **When** the user taps "Accept" on the recommendation
- **Then** the working weight for "Bench Press" is updated to 82.5 kg
- **And** the target reps are reset to 3
- **And** the recommendation is dismissed

#### 4. Scenario: User dismisses a weight increase recommendation
- **Given** the progression engine recommends increasing "Bench Press" from 80 kg to 82.5 kg
- **When** the user taps "Keep Current Weight"
- **Then** the working weight for "Bench Press" remains at 80 kg
- **And** the target reps remain at 5
- **And** the recommendation is dismissed

#### 5. Scenario: Weight increase respects user unit preference (lb)
- **Given** the user has set their unit preference to "lb"
- **And** the user has an exercise "Bench Press" with goal "Strength" at 175 lb
- **And** the exercise is classified as "upper"
- **And** the user completes a session where every set hits 5 reps
- **When** the progression engine evaluates the session
- **Then** the suggested new weight is 180 lb

#### 6. Scenario: Weight decrease suggested after 2 consecutive failed sessions
- **Given** the user has an exercise "Overhead Press" with goal "Strength" at 50 kg
- **And** the rep range bottom is 3 reps
- **And** the user has failed to hit 3 reps on any set for 2 consecutive sessions:

| session | set_1_reps | set_2_reps | set_3_reps |
| --- | --- | --- | --- |
| 1 | 2 | 2 | 1 |
| 2 | 2 | 1 | 1 |

- **When** the progression engine evaluates the second session
- **Then** a weight decrease is recommended for "Overhead Press"
- **And** the suggested new weight is 47.5 kg
- **And** the reason is "failed progression"

#### 7. Scenario: Single failed session does not trigger a decrease
- **Given** the user has an exercise "Overhead Press" with goal "Strength" at 50 kg
- **And** the user fails to hit target reps in 1 session
- **When** the progression engine evaluates the session
- **Then** no weight decrease is recommended for "Overhead Press"

#### 8. Scenario Outline: Inactivity warning shown based on days since last session
- **Given** the user last performed "Bench Press" <days> days ago at 80 kg
- **When** the user starts a new session containing "Bench Press"
- **Then** an inactivity warning is displayed for "Bench Press"
- **And** the warning suggests reducing weight by <reduction>%
- **And** the suggested deload weight is <deload_weight> kg

**Examples**

| days | reduction | deload_weight |
| --- | --- | --- |
| 15 | 10 | 72 |
| 28 | 10 | 72 |
| 30 | 20 | 64 |
| 56 | 20 | 64 |
| 60 | 30 | 56 |
| 90 | 30 | 56 |

#### 9. Scenario: No inactivity warning within 14 days
- **Given** the user last performed "Bench Press" 10 days ago at 80 kg
- **When** the user starts a new session containing "Bench Press"
- **Then** no inactivity warning is displayed for "Bench Press"

#### 10. Scenario: User accepts the inactivity deload suggestion
- **Given** the user last performed "Squat" 35 days ago at 100 kg
- **And** the app shows an inactivity warning suggesting 80 kg
- **When** the user taps "Reduce Weight"
- **Then** the working weight for "Squat" is updated to 80 kg
- **And** the warning is dismissed

#### 11. Scenario: User dismisses the inactivity deload suggestion
- **Given** the user last performed "Squat" 35 days ago at 100 kg
- **And** the app shows an inactivity warning suggesting 80 kg
- **When** the user taps "Keep Current Weight"
- **Then** the working weight for "Squat" remains at 100 kg
- **And** the warning is dismissed

#### 12. Scenario: Multiple exercises can have different inactivity statuses
- **Given** the user last performed "Bench Press" 5 days ago at 80 kg
- **And** the user last performed "Squat" 40 days ago at 100 kg
- **And** the user last performed "Overhead Press" 20 days ago at 45 kg
- **When** the user starts a session containing all three exercises
- **Then** no inactivity warning is shown for "Bench Press"
- **And** an inactivity warning is shown for "Squat" suggesting a 20% reduction
- **And** an inactivity warning is shown for "Overhead Press" suggesting a 10% reduction

#### 13. Scenario: User classifies an exercise as upper or lower body
- **Given** the user has an exercise "Dumbbell Row" without a body region
- **When** the user opens exercise settings for "Dumbbell Row"
- **And** sets the body region to "upper"
- **Then** "Dumbbell Row" uses upper-body weight increments
- **And** the Strength increment for "Dumbbell Row" is 2.5 kg

[Back to BDD index](WorkoutAssistant-BDD)
