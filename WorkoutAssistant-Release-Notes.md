# Workout Assistant - Release Notes

## v1.0.1 - March 2026

### Initial Public Release

The first public release of Workout Assistant — a cross-platform app that guides resistance training workouts with intelligent audio cues.

---

### Features

#### Workout Builder (FR-1)
- Create and save named workouts with multiple exercises
- Configure exercise name, body region, training goal, sets, reps, and weight
- Edit existing exercises within a workout
- Workouts persist across app restarts via local storage

#### Protocol Engine (FR-2)
- Automatic rep tempo derivation from training goal (Strength, Hypertrophy, Endurance)
- Rest periods determined by rep count (heavy/moderate/light)
- Default reps populated from training goal selection
- Evidence-based protocol table for all training parameters

#### Session Execution (FR-3)
- Guided walk-through of exercises with set and rep tracking
- Flexible exercise ordering — complete exercises in any order
- Shuffle mode to randomise exercise order
- Weight adjustment before each set (0.5 kg increments)
- Previous weight carry-over between sets
- Continuation sets for additional volume
- Automatic rest timer between sets

#### Audio Overlay (FR-4)
- Audio cues overlay on existing music or podcast playback
- Tone and speech cue modes
- Rep phase tempo guidance (eccentric, pause, concentric)
- Exercise and set announcements
- Background audio support on Android and iOS

#### Session Logging (FR-5)
- Automatic logging of every completed set
- Weight, reps, and timestamp recorded
- Session history with full breakdown

#### Progression Engine (FR-6)
- Double-progression weight increase recommendations
- 0.5 kg increment support for precise progression
- Inactivity detection with deload suggestions
- Per-exercise progression tracking

#### Progression Review (FR-7)
- Session history list with volume summaries
- Per-exercise weight and volume charts
- Personal record detection and tracking

### Platforms
- Android (Google Play - Alpha track)
- Web (browser-based)
- Desktop (Electron - Windows and macOS)

---

**March 2026**

---

[← Back to Workout Assistant](https://github.com/guido4f/company-docs/wiki/WorkoutAssistant) | [Home](https://github.com/guido4f/company-docs/wiki/Home)
