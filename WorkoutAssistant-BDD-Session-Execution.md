# Session Execution

Auto-generated from executable BDD scenarios for Workout Assistant.

Source: `src/__tests__/bdd/session_execution.feature`

## User intent
- As a user
- I want the app to guide me through each set and rest period
- So that I can focus entirely on my lift without watching a screen

## Scenarios

### Maps to: FR-3.1 through FR-3.8

#### 1. Scenario: Starting a session from a saved workout
- **When** the user taps "Start Session" on "Upper Body A"
- **Then** the session screen shows "Dumbbell Bench Press"
- **And** the set counter shows "Set 1 of 4"
- **And** a "Begin Set" button is prominently displayed
- **And** the target reps shows "5 reps"

#### 2. Scenario: Rep tempo cues fire during an active Strength set (2-1-1 tempo)
- **Given** a session is active on "Dumbbell Bench Press" (Strength — 2-1-1 tempo)
- **When** the user taps "Begin Set"
- **Then** an audio cue fires immediately labelled "Down"
- **And** an audio cue fires after 2 seconds labelled "Hold"
- **And** an audio cue fires after 1 further second labelled "Up"
- **And** the 2-1-1 cycle repeats until the user taps "Set Done"

#### 3. Scenario: Rep tempo cues fire during an active Hypertrophy set (3-1-2 tempo)
- **Given** a session is active on "Incline Row" (Hypertrophy — 3-1-2 tempo)
- **When** the user taps "Begin Set"
- **Then** an audio cue fires immediately labelled "Down"
- **And** an audio cue fires after 3 seconds labelled "Hold"
- **And** an audio cue fires after 1 further second labelled "Up"
- **And** the 3-1-2 cycle repeats until the user taps "Set Done"

#### 4. Scenario: Rep tempo cues fire during a Muscular Endurance set (2-0-1 tempo)
- **Given** a session is active on "Leg Press" (Muscular Endurance — 2-0-1 tempo)
- **When** the user taps "Begin Set"
- **Then** an audio cue fires immediately labelled "Down"
- **And** an audio cue fires after 2 seconds labelled "Up"
- **And** no "Hold" cue fires between them
- **And** the 2-0-1 cycle repeats until the user taps "Set Done"

#### 5. Scenario: Rest countdown begins immediately after a set is marked complete
- **Given** a set of "Dumbbell Bench Press" is in progress
- **When** the user taps "Set Done"
- **Then** the session screen switches to the rest countdown view
- **And** the countdown starts from the Strength default rest value
- **And** an audio cue announces the rest duration, e.g. "Rest — 4 minutes"

#### 6. Scenario: Audible warnings fire as rest period nears its end
- **Given** the rest countdown is running
- **When** 5 seconds of rest remain
- **Then** an audio cue fires: "5 seconds"
- **When** rest reaches zero
- **Then** an audio cue fires: "Next set — Dumbbell Bench Press"
- **And** the session screen returns to the "Begin Set" view

#### 7. Scenario: Session advances automatically to the next set
- **Given** set 1 of "Dumbbell Bench Press" has been completed
- **And** the rest countdown has reached zero
- **Then** the session automatically advances to set 2 of "Dumbbell Bench Press"
- **And** the set counter shows "Set 2 of 4"

#### 8. Scenario: Session advances to the next exercise after the final set
- **Given** set 4 of "Dumbbell Bench Press" has been completed
- **And** the rest countdown has reached zero
- **Then** the session advances to the first set of "Incline Row"
- **And** the exercise name updates on screen

#### 9. Scenario: User skips a set without recording data
- **Given** a session is active on set 2 of "Dumbbell Bench Press"
- **When** the user taps "Skip Set"
- **Then** no set record is created for set 2
- **And** the session advances to set 3 of "Dumbbell Bench Press"

#### 10. Scenario: User skips rest early
- **Given** the rest countdown is active with 90 seconds remaining
- **When** the user taps "Skip Rest"
- **Then** the countdown stops immediately
- **And** the session advances to the next set without waiting

#### 11. Scenario: User pauses and resumes a session
- **Given** a rest countdown is in progress with 60 seconds remaining
- **When** the user taps "Pause Session"
- **Then** the countdown freezes
- **And** all audio cues stop
- **When** the user taps "Resume Session"
- **Then** the countdown continues from 60 seconds
- **And** audio cues resume on schedule

#### 12. Scenario: Session state survives an incoming phone call
- **Given** a set is in progress for "Incline Row"
- **When** the user receives and answers an incoming phone call
- **Then** all audio cues are suspended immediately
- **And** the session timer is paused
- **When** the call ends
- **Then** the session resumes from the paused state
- **And** no set data is lost

#### 13. Scenario: Session continues with screen locked
- **Given** a session is active and a set is in progress
- **When** the user presses the power button to lock the screen
- **Then** audio cues continue to fire on schedule
- **And** the foreground service notification displays the current exercise and set number

- @wearos

#### 14. Scenario: WearOS companion shows current phase and completes a set
- **Given** the user's WearOS device has the RepRhythm companion app installed
- **And** a session is active on the phone
- **When** the rep phase changes to "Up"
- **Then** the watch face updates to show "Up"
- **When** the user taps "Set Done" on the watch
- **Then** the phone session advances to the rest countdown
- **And** the watch displays the rest countdown

[Back to BDD index](WorkoutAssistant-BDD)
