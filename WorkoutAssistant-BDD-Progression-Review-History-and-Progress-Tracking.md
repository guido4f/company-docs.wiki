# Progression Review — History and Progress Tracking

Auto-generated from executable BDD scenarios for Workout Assistant.

Source: `src/__tests__/bdd/progression_review.feature`

## User intent
- As a user
- I want to review my workout history and see how my lifts have progressed
- So that I can stay motivated and spot plateaus early

## Scenarios

### ──────────────────────────────────────────────

#### 1. Scenario: History screen lists sessions in reverse chronological order
- **When** the user navigates to the History screen
- **Then** the session list shows the most recent session first
- **And** each entry displays the workout name, date, and number of exercises completed

#### 2. Scenario: Tapping a session shows the full breakdown
- **When** the user taps the session from "2026-02-13"
- **Then** the session detail screen shows:

| exercise | set | weight_kg | reps |
| --- | --- | --- | --- |
| Bench Press | 1 | 80 | 5 |
| Bench Press | 2 | 80 | 5 |
| Bench Press | 3 | 80 | 5 |
| Bench Press | 4 | 80 | 5 |

- **And** the total session duration is displayed
- **And** the total volume (sets x reps x weight) is displayed

#### 3. Scenario: Incomplete sessions are visually distinguished
- **Given** the user has an incomplete session from "2026-02-17"
- **When** the user views the History screen
- **Then** the incomplete session is visually marked (e.g., with an "Incomplete" badge)
- **And** tapping it shows only the sets that were completed

#### 4. Scenario: Exercise progress screen shows weight over time
- **When** the user navigates to the progress screen for "Bench Press"
- **Then** a line chart is displayed with dates on the X axis
- **And** working weight (kg) on the Y axis
- **And** data points at:

| date | weight_kg |
| --- | --- |
| 2026-02-01 | 75 |
| 2026-02-05 | 77.5 |
| 2026-02-09 | 80 |
| 2026-02-13 | 80 |

#### 5. Scenario: Volume overlay on the progress chart
- **When** the user enables the "Show Volume" toggle on the progress chart
- **Then** a secondary line or bar series shows total volume per session
- **And** volume is calculated as sum of (weight x reps) across all sets

#### 6. Scenario: Tapping a data point shows the session breakdown
- **Given** the user is viewing the progress chart for "Bench Press"
- **When** the user taps the data point for "2026-02-09"
- **Then** a popup shows the set-by-set breakdown for that session:

| set | weight_kg | reps |
| --- | --- | --- |
| 1 | 80 | 4 |
| 2 | 80 | 4 |
| 3 | 80 | 4 |
| 4 | 80 | 3 |

#### 7. Scenario: Filter history by exercise name
- **When** the user opens the History screen
- **And** filters by exercise "Squat"
- **Then** only sessions containing "Squat" are shown
- **And** "Bench Press"-only sessions are hidden

#### 8. Scenario: Filter history by date range
- **When** the user opens the History screen
- **And** sets the date range from "2026-02-05" to "2026-02-13"
- **Then** only sessions within that date range are shown
- **And** the session from "2026-02-01" is hidden

#### 9. Scenario: Personal record is highlighted in history
- **Given** "Bench Press" has a weight PR of 80 kg set on "2026-02-09"
- **When** the user views the History screen
- **Then** the session on "2026-02-09" shows a PR badge for "Bench Press"

#### 10. Scenario: Exercise progress screen shows current PR
- **When** the user navigates to the progress screen for "Bench Press"
- **Then** the current PR is displayed as "80 kg x 5 reps (13 Feb 2026)"
- **And** the PR data point is highlighted on the chart

#### 11. Scenario: New PR is celebrated after a session
- **Given** the user's previous best for "Squat" was 105 kg x 3 reps
- **When** the user completes a set of "Squat" at 105 kg for 5 reps
- **And** the session ends
- **Then** a personal record notification is shown: "New PR: Squat — 105 kg x 5 reps"

[Back to BDD index](WorkoutAssistant-BDD)
