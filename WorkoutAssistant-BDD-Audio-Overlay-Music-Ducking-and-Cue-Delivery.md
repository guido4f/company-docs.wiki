# Audio Overlay — Music Ducking and Cue Delivery

Auto-generated from executable BDD scenarios for Workout Assistant.

Source: `src/__tests__/bdd/audio_overlay.feature`

## User intent
- As a user
- I want workout cues overlaid on my music without stopping playback
- So that my listening experience is not disrupted during a session

## Scenarios

### Maps to: FR-4.1 through FR-4.6

#### 1. Scenario: Cue ducks media audio then restores it
- **When** a phase cue is scheduled to fire
- **Then** the system AudioFocus is requested transiently before the cue plays
- **And** the media app reduces its volume in response to the ducking request
- **And** the cue audio plays at the configured cue volume
- **And** the media volume is fully restored within 500ms of cue completion

#### 2. Scenario: Media volume is not permanently affected after a full session
- **Given** multiple cues have fired during a session
- **When** the session ends
- **Then** the media app is playing at the same volume level as before the session started

#### 3. Scenario: Tone cues use distinct sounds per phase
- **Given** the user has "Tones" selected as the cue mode (default)
- **When** the eccentric phase cue fires
- **Then** a low-pitch tone plays
- **When** the pause phase cue fires
- **Then** a mid-pitch tone plays
- **When** the concentric phase cue fires
- **Then** a high-pitch tone plays
- **When** the rest-end cue fires
- **Then** a distinctive double-tone plays

#### 4. Scenario: Spoken cue mode announces phase name
- **Given** the user has "Spoken Cues" selected in Settings
- **When** the eccentric phase begins
- **Then** the TTS engine announces "Down"
- **When** the pause phase begins
- **Then** the TTS engine announces "Hold"
- **When** the concentric phase begins
- **Then** the TTS engine announces "Up"

#### 5. Scenario: Spoken cue announces rest duration at the start of each rest period
- **Given** the user has "Spoken Cues" selected in Settings
- **And** a Strength set has just been completed
- **When** the rest period begins
- **Then** the TTS engine announces "Rest — 4 minutes"

#### 6. Scenario: Cue volume is independently adjustable
- **Given** the user navigates to Settings > Audio
- **When** the user sets cue volume to 70%
- **And** media is playing at 100%
- **Then** cues play at 70% of the maximum device volume
- **And** the media app continues at its own volume level unaffected by the setting

#### 7. Scenario: Audio cues fire when screen is locked
- **Given** a set is in progress
- **When** the user locks the screen
- **Then** the phase cues continue to fire on schedule through the device speaker or headphones
- **And** no cue is skipped due to the screen lock

#### 8. Scenario: Cues are routed to connected Bluetooth headphones
- **Given** the user's Bluetooth headphones are connected and active
- **And** music is routing through the Bluetooth device
- **When** a phase cue fires
- **Then** the cue audio plays through the Bluetooth headphones
- **And** not through the device speaker

#### 9. Scenario: Cue mode can be switched between Tones and Spoken
- **Given** the user is on the Settings screen
- **When** the user changes cue mode from "Tones" to "Spoken Cues"
- **And** returns to an active session
- **Then** subsequent cues use the TTS engine
- **When** the user changes cue mode back to "Tones"
- **Then** subsequent cues use tone audio

#### 10. Scenario: No cue fires when session is paused
- **Given** the user has paused the session
- **When** the time at which a phase cue would normally fire passes
- **Then** no audio cue is emitted
- **And** the media app continues playing at full volume without ducking

[Back to BDD index](WorkoutAssistant-BDD)
