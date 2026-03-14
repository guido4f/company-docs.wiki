# Workout Assistant User Guide

This guide covers all features and settings in the Workout Assistant app.

---

## Getting Started

### Creating Your First Workout

1. Open the app and navigate to the **Workouts** tab
2. Tap **New Workout**
3. Give your workout a name (e.g., "Upper Body", "Full Body A")
4. Add exercises using the **Add Exercise** button

### Adding Exercises

For each exercise, configure:

| Field | Description |
|-------|-------------|
| **Name** | The exercise name (e.g., "Bench Press", "Squat") |
| **Body Region** | Upper Body, Lower Body, or Core |
| **Training Goal** | Strength, Hypertrophy, or Endurance |
| **Sets** | Number of sets (default based on goal) |
| **Reps** | Target reps per set (default based on goal) |
| **Weight (kg)** | Starting weight in kilograms |

The training goal automatically determines sensible defaults for reps. You can always override these.

### Editing Exercises

Tap on any exercise in the workout builder to edit its properties. Changes are saved when you confirm.

---

## Training Goals and Protocols

The app uses evidence-based protocols for each training goal:

| Goal | Rep Range | Tempo | Rest Period |
|------|-----------|-------|-------------|
| **Strength** | 1-6 reps | 2-0-1-1 (slow eccentric) | ~240 seconds |
| **Hypertrophy** | 7-14 reps | 3-1-2-0 (time under tension) | ~90 seconds |
| **Endurance** | 15-25 reps | 2-0-1-0 (moderate pace) | ~45 seconds |

### Tempo Notation

Tempo is written as four numbers: **Eccentric-Pause-Concentric-Pause**

- **Eccentric**: The lowering/lengthening phase (e.g., lowering the bar in a bench press)
- **Pause at bottom**: Hold at the stretched position
- **Concentric**: The lifting/shortening phase (e.g., pressing the bar up)
- **Pause at top**: Hold at the contracted position

Example: A tempo of 3-1-2-0 means:
- 3 seconds lowering
- 1 second pause at the bottom
- 2 seconds lifting
- 0 seconds pause at the top

### Rest Periods

Rest periods are automatically determined by your rep count:
- **1-6 reps** (heavy/strength): ~240 seconds rest
- **7-14 reps** (moderate/hypertrophy): ~90 seconds rest
- **15+ reps** (light/endurance): ~45 seconds rest

---

## Running a Session

### Starting a Session

1. Navigate to a saved workout
2. Tap **Start Session**
3. The app shows the "Ready to Start" screen with your exercise list

### Shuffle Mode

Before starting, you can tap the **Shuffle** button to randomise the exercise order. This is useful for:
- Varying which exercises you do when fresh
- Preventing staleness in routine ordering

### During a Session

The session screen shows:
- **Current exercise** name and details
- **Set progress** (e.g., "Set 2 of 4")
- **Phase indicator** showing the current rep phase (eccentric, pause, concentric)
- **Weight** for the current set

### Flexible Exercise Ordering

You don't have to follow the prescribed order. During rest periods, you can select a different exercise from the exercise picker. This is useful when:
- The equipment for the next exercise is occupied
- You want to superset exercises
- You prefer a different flow on a given day

### Adjusting Weight Before a Set

Before each set begins, you can adjust the weight using the +/- buttons (0.5 kg increments). The app carries over the previous weight you used for that exercise.

### Completing a Set

After each set, you record:
- **Actual reps completed** (may differ from target)
- **Actual weight used** (pre-filled from what was set)
- **Difficulty rating** (optional, for future progression logic)

### Rest Periods

After completing a set, the rest timer starts automatically. The rest duration is based on your rep count. During rest, you can:
- See the countdown timer
- Select the next exercise if you want to change order

### Continuation Sets

When all prescribed sets are complete for an exercise, you can add a **continuation set** to do additional volume. This is useful for:
- Drop sets
- Back-off sets
- Extra volume when you're feeling strong

### Session Completion

When all sets for all exercises are complete, the session summary shows:
- Total sets and reps completed
- Total volume (weight x reps)
- Any personal records achieved

---

## Progression System

### Double Progression

The app uses a double-progression model:

1. Start at the **bottom** of your rep range with a given weight
2. Each session, try to increase reps
3. When you can complete all sets at the **top** of the rep range, increase weight
4. Drop back to the bottom of the rep range with the new weight

Example (Hypertrophy, 8-12 rep range):
- Session 1: 60 kg x 8, 8, 8 reps
- Session 2: 60 kg x 9, 9, 8 reps
- Session 3: 60 kg x 10, 10, 10 reps
- Session 4: 60 kg x 12, 12, 11 reps
- Session 5: 60 kg x 12, 12, 12 reps → **Increase to 61 kg**
- Session 6: 61 kg x 8, 8, 8 reps (start over)

### Weight Increments

The default weight increment is 0.5 kg. This allows for precise, sustainable progression — especially important for upper body exercises and smaller muscle groups.

### Deload Detection

If you haven't trained an exercise for an extended period, the app detects inactivity and suggests a deload (percentage reduction in weight) to account for detraining. This helps prevent injury when returning after a break.

---

## Audio Cues

### Cue Modes

| Mode | Description |
|------|-------------|
| **Tones** | Short beep/tone sounds for phase transitions |
| **Speech** | Voice announcements (exercise name, set number, phase) |
| **Both** | Tones for tempo, speech for exercise/set announcements |

### What You'll Hear

During a session, audio cues include:
- Exercise name announcement at the start of each exercise
- Set number announcement
- Tempo cues during reps (phase transitions)
- Rest period countdown warnings
- Session completion announcement

### Background Audio

The app is designed to overlay cues on your existing audio:
- **Android**: Uses a foreground service notification to stay alive in the background
- **iOS**: Uses the audio background mode to prevent suspension
- Your music or podcast continues playing; cues mix in on top

---

## History and Progress

### Session History

The **History** tab shows all completed sessions with:
- Date and duration
- Workout name
- Total volume

Tap any session to see the full breakdown.

### Exercise Progress

From the session detail screen, tap any exercise to see:
- Weight progression over time
- Volume trends
- Personal records

### Personal Records

The app tracks PRs based on the product of weight and reps (volume per set). A new PR is flagged when you exceed your previous best for a given exercise.

---

## Settings

### Available Preferences

| Setting | Options | Default |
|---------|---------|---------|
| **Unit System** | Metric (kg) / Imperial (lb) | Metric |
| **Weight Increment** | 0.25 / 0.5 / 1.0 / 1.25 / 2.5 kg | 0.5 kg |
| **Audio Cue Mode** | Tones / Speech / Both | Both |

---

## Tips for Best Results

1. **Use headphones** — Audio cues are much more effective with headphones, especially in a noisy gym
2. **Trust the rest timer** — Resting the prescribed amount is as important as the lifting itself
3. **Be honest with reps** — Log what you actually did, not what you planned. The progression algorithm needs accurate data
4. **Use shuffle occasionally** — Varying exercise order prevents pattern staleness
5. **Don't skip the deload** — If the app suggests a deload after time off, take it. Your tendons will thank you

---

[← Back to Workout Assistant](https://github.com/guido4f/company-docs/wiki/WorkoutAssistant) | [Home](https://github.com/guido4f/company-docs/wiki/Home)
