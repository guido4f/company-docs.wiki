# Protocol Engine — Goal-to-Protocol Mapping

Auto-generated from executable BDD scenarios for Workout Assistant.

Source: `src/__tests__/bdd/protocol_engine.feature`

## User intent
- As the app
- I want to automatically derive rep tempo and rest parameters from a training goal
- So that the user does not need to configure timing manually

## Scenarios

### Maps to: FR-2.1, FR-2.2, FR-2.3

#### 1. Scenario Outline: Correct protocol is assigned per training goal
- **Given** the user starts a session containing an exercise with goal "<goal>"
- **When** the protocol engine initialises for that exercise
- **Then** the eccentric phase duration is <eccentric> seconds
- **And** the pause phase duration is <pause> seconds
- **And** the concentric phase duration is <concentric> seconds
- **And** the inter-set rest minimum is <rest_min> seconds
- **And** the inter-set rest maximum is <rest_max> seconds

**Examples**

| goal | eccentric | pause | concentric | rest_min | rest_max |
| --- | --- | --- | --- | --- | --- |
| Strength | 2 | 1 | 1 | 180 | 300 |
| Hypertrophy | 3 | 1 | 2 | 60 | 120 |
| Muscular Endurance | 2 | 0 | 1 | 30 | 60 |

#### 2. Scenario: Default rest value falls within the goal's range
- **Given** the user has not customised the rest duration
- **When** a session starts with a "Strength" exercise
- **Then** the default rest timer is set to a value between 180 and 300 seconds

#### 3. Scenario: Advanced user overrides the concentric tempo for a single exercise
- **Given** the user has an exercise "Bench Press" with goal "Hypertrophy"
- **And** the default concentric duration is 2 seconds
- **When** the user opens advanced settings for "Bench Press"
- **And** sets the concentric duration to 3 seconds
- **And** saves the exercise
- **Then** the session uses a concentric duration of 3 seconds for "Bench Press"
- **And** the eccentric duration remains 3 seconds
- **And** the pause duration remains 1 second

#### 4. Scenario: Override is scoped to the exercise, not the goal globally
- **Given** the user has two exercises with goal "Hypertrophy":

| exercise |
| --- |
| Bench Press |
| Incline Fly |

- **And** the user overrides the concentric duration to 4 seconds for "Bench Press" only
- **When** a session starts
- **Then** "Bench Press" uses a concentric duration of 4 seconds
- **And** "Incline Fly" uses the default Hypertrophy concentric duration of 2 seconds

#### 5. Scenario: User creates a custom training goal
- **Given** the user navigates to Settings > Protocol Library
- **When** the user taps "Add Custom Goal"
- **And** enters the name "Explosive Power"
- **And** sets eccentric to 2 seconds, pause to 0 seconds, concentric to 1 second
- **And** sets rest range minimum to 120 seconds and maximum to 180 seconds
- **And** saves the custom goal
- **Then** "Explosive Power" is available in the training goal selector
- **And** exercises tagged with "Explosive Power" use the defined protocol

[Back to BDD index](WorkoutAssistant-BDD)
