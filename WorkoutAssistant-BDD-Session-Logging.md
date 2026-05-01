# Session Logging

Auto-generated from executable BDD scenarios for Workout Assistant.

Source: `src/__tests__/bdd/session_logging.feature`

## User intent
- As a user
- I want every completed set and session recorded automatically
- So that I have an accurate history of what I actually lifted

## Scenarios

### Maps to: FR-5.1, FR-5.2, FR-5.3, FR-5.4, FR-5.5, FR-5.6

#### 1. Scenario: Each completed set is recorded with weight, reps, and timestamp
- **Given** the user starts a session on "Upper Body A"
- **And** the session begins at "2026-03-10T18:00:00"
- **When** the user completes set 1 of "Dumbbell Bench Press" with 80 kg for 5 reps
- **Then** the session log contains a set record:

| exercise | set | weight_kg | reps | timestamp |
| --- | --- | --- | --- | --- |
| Dumbbell Bench Press | 1 | 80 | 5 | 2026-03-10T18:00:00 |

#### 2. Scenario: User adjusts actual reps when they fail to hit the target
- **Given** the user is on set 3 of "Dumbbell Bench Press"
- **And** the target is 5 reps at 80 kg
- **When** the user taps "Set Done"
- **Then** the app shows the set complete form pre-filled with 5 reps and 80 kg
- **When** the user changes the actual reps to 4
- **And** confirms the set record
- **Then** the session log records set 3 as 80 kg for 4 reps

#### 3. Scenario: User adjusts weight mid-session
- **Given** the user is on set 2 of "Incline Row"
- **And** the prescribed weight is 30 kg
- **When** the user taps "Set Done"
- **And** changes the actual weight to 32.5 kg and reps to 10
- **And** confirms the set record
- **Then** the session log records set 2 as 32.5 kg for 10 reps
- **And** the prescribed weight for subsequent sets of "Incline Row" remains 30 kg

#### 4. Scenario: User records RPE for a set
- **Given** the user has RPE tracking enabled in settings
- **When** the user completes set 1 of "Dumbbell Bench Press"
- **Then** the set complete form includes an RPE selector from 1 to 10
- **When** the user selects RPE 8 and confirms
- **Then** the session log records the set with RPE 8

#### 5. Scenario: Completed session is saved as a log entry
- **Given** the user has completed all sets in workout "Upper Body A"
- **When** the session ends
- **Then** a session log entry is created containing:

| field | value |
| --- | --- |
| workout_name | Upper Body A |
| date | 2026-03-10 |
| total_sets | 7 |
| total_duration | the elapsed time from start to end |

- **And** the log entry contains 4 set records for "Dumbbell Bench Press"
- **And** the log entry contains 3 set records for "Incline Row"

#### 6. Scenario: Session logs persist after app restart
- **Given** the user has completed a session on "Upper Body A"
- **When** the app is closed and relaunched
- **And** the user navigates to the History screen
- **Then** the session for "Upper Body A" is visible in the list
- **And** all set records are intact

#### 7. Scenario: Incomplete session is saved when the user ends early
- **Given** the user has completed 2 of 4 sets of "Dumbbell Bench Press"
- **When** the user taps "End Session"
- **And** confirms they want to end early
- **Then** a session log entry is created with 2 set records
- **And** the log entry is marked as incomplete

[Back to BDD index](WorkoutAssistant-BDD)
