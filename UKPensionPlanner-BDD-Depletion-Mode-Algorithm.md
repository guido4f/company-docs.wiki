# Depletion Mode Algorithm

Auto-generated from executable BDD scenarios for UK Pension Planner.

Source: `src/__tests__/bdd/depletion-mode.feature`

## User intent
- As a user planning retirement
- I want the depletion algorithm to find the best sustainable income
- So that my funds deplete at exactly my target age

## Scenarios

### Core Depletion Behavior

#### 1. Scenario: Depletion mode finds sustainable income that depletes at target age
- **Given** a person with 500000 pension and 100000 ISA
- **And** a target depletion age of 90
- **And** income ratio of 5:3 before and after age 67
- **When** I run depletion mode calculations
- **Then** the best strategy should deplete within 2 years of target age
- **And** the monthly income should be greater than 0

#### 2. Scenario: Strategies that deplete early should not be selected as best
- **Given** a person with 500000 pension and 100000 ISA
- **And** a target depletion age of 90
- **When** I run depletion mode calculations
- **Then** the best strategy should NOT deplete more than 5 years before target age
- **And** strategies that deplete early should have lower priority

### Income Verification at Depletion

#### 3. Scenario: Income in final year before depletion matches calculated sustainable income
- **Given** a person with 500000 pension and 100000 ISA
- **And** a target depletion age of 90
- **And** income ratio of 5:3 before and after age 67
- **When** I run depletion mode and get the best strategy result
- **Then** the income in the last year before depletion should match the calculated monthly income
- **And** the income should include state pension after age 67

#### 4. Scenario: Depletion mode respects income ratio before and after threshold
- **Given** a person born on "1970-01-15" with 600000 pension
- **And** a target depletion age of 85
- **And** income ratio of 6:4 before and after age 67
- **When** I run depletion mode calculations
- **Then** the monthly income before age 67 should be 1.5 times the income after age 67

### Strategy Selection Priority

#### 5. Scenario: Sustainable strategies are preferred over depleting strategies
- **Given** two depletion results where one depletes at target and one depletes 10 years early
- **When** I find the best strategy
- **Then** the strategy that depletes at target should be selected
- **And** the early-depleting strategy should not be selected despite higher income

#### 6. Scenario: Among converged strategies, highest income wins
- **Given** two depletion results that both deplete within 1 year of target
- **And** the first has monthly income of 3000 and the second has 3500
- **When** I find the best strategy
- **Then** the strategy with 3500 monthly income should be selected

#### 7. Scenario: Among equal income strategies, highest net income wins
- **Given** two depletion results with same monthly income of 3000
- **And** the first has total tax of 50000 and the second has 45000
- **When** I find the best strategy
- **Then** the strategy with 45000 total tax should be selected

### Edge Cases

#### 8. Scenario: Depletion mode handles very large pension pots
- **Given** a person with 2000000 pension and 500000 ISA
- **And** a target depletion age of 95
- **When** I run depletion mode calculations
- **Then** all strategies should converge
- **And** the sustainable income should be higher than with smaller pots

#### 9. Scenario: Depletion mode handles small pension pots
- **Given** a person with 100000 pension and 20000 ISA
- **And** a target depletion age of 85
- **When** I run depletion mode calculations
- **Then** the algorithm should still find a sustainable income
- **And** the monthly income should be modest but positive

### Pension-to-ISA should outperform ISA-First in most scenarios

#### 10. Scenario: Pension-to-ISA strategy should be considered for best selection
- **Given** a couple with combined 1000000 pension and 1400000 ISA
- **And** a target depletion age of 90
- **When** I run depletion mode calculations including pension-to-ISA strategies
- **Then** the best strategy should NOT be ISA-First if it depletes significantly earlier
- **And** pension-to-ISA strategies should be evaluated fairly

### Convergence Quality

#### 11. Scenario: Strategies closer to target age are preferred
- **Given** a depletion result that depletes exactly at target age 90
- **And** another that depletes 2 years early at age 88
- **When** comparing convergence quality
- **Then** the exact target hit should have convergence error of 0
- **And** the early depletion should have negative convergence error
- **And** the exact target should be ranked higher

[Back to BDD index](UKPensionPlanner-BDD)
