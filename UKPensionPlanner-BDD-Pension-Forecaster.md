# Pension Forecaster

Auto-generated from executable BDD scenarios for UK Pension Planner.

Source: `src/__tests__/bdd/pension-forecaster.feature`

## User intent
- As a user planning my retirement
- I want to simulate my pension drawdown
- So that I can make informed decisions about my retirement

## Scenarios

### Person Age Calculations

#### 1. Scenario: Calculate age in tax year for summer birthday
- **Given** a person born on "1971-07-15"
- **When** I calculate their age in tax year 2026
- **Then** their age should be 55

#### 2. Scenario: Calculate age in tax year for winter birthday
- **Given** a person born on "1971-02-10"
- **When** I calculate their age in tax year 2026
- **Then** their age should be 56

### Tax Calculations

#### 3. Scenario: Income below personal allowance pays no tax
- **Given** taxable income of 10000
- **When** I calculate UK income tax
- **Then** the tax should be 0

#### 4. Scenario: Income in basic rate band pays 20% on excess
- **Given** taxable income of 20000
- **When** I calculate UK income tax
- **Then** the tax should be approximately 1486

#### 5. Scenario: Income in higher rate band pays 40% on excess
- **Given** taxable income of 60000
- **When** I calculate UK income tax
- **Then** the tax should be approximately 11432

#### 6. Scenario: Personal allowance tapers above 100k
- **Given** income of 110000
- **When** I calculate the personal allowance
- **Then** it should be 7570

#### 7. Scenario: Personal allowance fully tapered at 125140
- **Given** income of 125140
- **When** I calculate the personal allowance
- **Then** it should be 0

### Pension Growth

#### 8. Scenario: Pension grows at configured rate
- **Given** a pension pot of 500000
- **And** a growth rate of 5 percent
- **When** growth is applied for 1 year
- **Then** the pension should be approximately 525000

### PCLS (25% Tax-Free)

#### 9. Scenario: Take 25% PCLS lump sum
- **Given** a pension pot of 400000
- **When** I take the PCLS lump sum
- **Then** I should receive 100000 tax free
- **And** the crystallised pot should be 300000

### Pension Access Age

#### 10. Scenario: Pension access age gates withdrawals until eligible
- **Given** a retired person aged 54 with pension access age 55 and 30000 ISA
- **And** an annual income requirement of 24000
- **When** I run a tax-optimized simulation for 2 years
- **Then** the first year should use ISA only
- **And** the second year should include pension withdrawals

### Crystallisation Rules

#### 11. Scenario: Gradual crystallisation after PCLS is fully taxable
- **Given** a person with 10000 uncrystallised pension and PCLS already taken
- **When** I crystallise 10000
- **Then** the tax-free portion should be 0
- **And** the taxable portion should be 10000

#### 12. Scenario: UFPLS keeps 25% tax-free on each withdrawal
- **Given** a pension pot of 100000
- **When** I take a UFPLS withdrawal of 20000
- **Then** 5000 should be tax free and 15000 taxable
- **And** the uncrystallised pot should reduce by 20000
- **And** the crystallised pot should remain 0

#### 13. Scenario: LSA and LSDBA cap tax-free cash during gradual crystallisation
- **Given** a person with 20000 uncrystallised pension
- **And** remaining LSA is 2000 and remaining LSDBA is 1500
- **When** I crystallise 10000 under allowance limits
- **Then** the capped tax-free portion should be 1500
- **And** the capped taxable portion should be 8500

#### 14. Scenario: Pre-2024 LTA usage reduces starting LSA and LSDBA
- **Given** a person with 30 percent LTA used before April 2024
- **When** I initialize people with LTA history
- **Then** remaining LSA should be approximately 187792.5
- **And** remaining LSDBA should be approximately 992617.5

### Pension Contributions

#### 15. Scenario: Pension contributions are grossed up and capped by allowance
- **Given** a working person with 8000 net pension contribution and 2000 employer contribution
- **And** a pension annual allowance of 10000
- **When** I run a simulation for 1 year
- **Then** the personal gross contribution should be capped at 8000
- **And** the basic rate relief should be 1600
- **And** the net contribution should be reduced to 6400
- **And** the total pension added should be 10000

#### 16. Scenario: Employer contributions are capped by allowance
- **Given** a working person with 0 net pension contribution and 12000 employer contribution
- **And** a pension annual allowance of 10000
- **When** I run a simulation for 1 year
- **Then** the employer contribution should be capped at 10000
- **And** the total pension added should be 10000

#### 17. Scenario: ISA-to-SIPP transfer respects remaining allowance
- **Given** a working person with 8000 net pension contribution and 0 employer contribution
- **And** a pension annual allowance of 10000
- **And** ISA-to-SIPP is enabled with 10000 ISA balance
- **When** I run a simulation for 1 year with ISA-to-SIPP enabled
- **Then** the ISA-to-SIPP transfer should be 0

#### 18. Scenario: MPAA limits future pension contributions after flexible taxable access
- **Given** a working person aged 57 with 300000 pension and 30000 salary
- **And** personal pension contribution is 16000 net per year
- **And** pension annual allowance is 60000
- **And** annual income requirement is 0
- **When** I run a pension-to-ISA proactive simulation for 2 years for MPAA
- **Then** year 1 should include taxable pension withdrawals
- **And** year 2 gross pension contribution should be capped at 10000
- **And** year 2 net pension contribution should be 8000

#### 19. Scenario: Saving contribution optimizes to pension when tax relief is better
- **Given** a working person aged 55 with 10000 annual saving contribution
- **And** savings contribution destination is optimize
- **When** I run an optimized simulation for 1 year
- **Then** saving contributions should go to pension

#### 20. Scenario: Saving contribution optimizes to ISA when pension allowance is exhausted
- **Given** a working person aged 55 with 10000 annual saving contribution
- **And** savings contribution destination is optimize
- **And** pension annual allowance is 0 for optimized savings
- **When** I run an optimized simulation for 1 year
- **Then** saving contributions should go to ISA

#### 21. Scenario: Saving contribution goes to pension when destination is pension
- **Given** a working person aged 55 with 10000 annual saving contribution
- **And** savings contribution destination is pension
- **When** I run an optimized simulation for 1 year
- **Then** saving contributions should go to pension

#### 22. Scenario: Saving contribution goes to ISA when destination is ISA
- **Given** a working person aged 55 with 10000 annual saving contribution
- **And** savings contribution destination is isa
- **When** I run an optimized simulation for 1 year
- **Then** saving contributions should go to ISA

### Withdrawal Strategy - Tax Optimized

#### 23. Scenario: Tax optimized fills personal allowance first
- **Given** a person with 500000 pension and 100000 ISA
- **And** an annual income requirement of 30000
- **When** I run a tax-optimized simulation for 1 year
- **Then** pension should be used to fill personal allowance

#### 24. Scenario Outline: Additional drawdown orders produce withdrawals in retirement
- **Given** a retired person aged 60 with 500000 pension and 100000 ISA
- **And** an annual income requirement of 30000
- **When** I run a "<drawdownOrder>" drawdown simulation for 1 year
- **Then** the simulation should produce 1 year
- **And** total withdrawals should be greater than 0

**Examples**

| drawdownOrder |
| --- |
| FillBasicRate |
| StatePensionBridge |
| BucketStrategy |
| ConstantPound |
| FloorWithUpside |
| PensionOnly |

### Pension to ISA

#### 25. Scenario: Maximize couple ISA tops up ISA deposits to the annual allowance
- **Given** a retired person aged 67 with 200000 pension and 0 ISA
- **And** a state pension amount of 40000
- **And** an annual income requirement of 45000
- **When** I run a pension-to-ISA simulation with maximize couple ISA for 1 year
- **Then** ISA deposits should reach the annual allowance

#### 26. Scenario: Maximize couple ISA splits deposits across both ISA allowances
- **Given** a retired couple aged 67 with:

| Person | Pension | ISA |
| --- | --- | --- |
| Person1 | 400000 | 0 |
| Person2 | 400000 | 0 |

- **And** a state pension amount of 0
- **And** an annual income requirement of 100000
- **When** I run a pension-to-ISA simulation with maximize couple ISA for 1 year
- **Then** ISA deposits should reach the annual allowance
- **And** each person should reach their ISA annual limit

#### 27. Scenario: Pension-to-ISA proactive deposits when work income covers expenses
- **Given** a working person aged 60 with 200000 pension, 0 ISA, and 40000 work income
- **And** a retirement age of 65
- **And** an annual income requirement of 30000
- **When** I run a pension-to-ISA proactive simulation for 1 year
- **Then** ISA deposits should be greater than 0
- **And** net required should be 0

#### 28. Scenario: Pension-to-ISA proactive maximizes ISA allowances for a working couple
- **Given** a working couple aged 60 with:

| Person | Pension | ISA | WorkIncome |
| --- | --- | --- | --- |
| Person1 | 400000 | 0 | 40000 |
| Person2 | 400000 | 0 | 40000 |

- **When** I run a pension-to-ISA proactive simulation with maximize couple ISA for 1 year
- **Then** ISA deposits should reach the annual allowance
- **And** each person should reach their ISA annual limit

#### 29. Scenario: Pension-to-ISA proactive maximize enters higher rate band
- **Given** a working person aged 60 with 800000 pension, 0 ISA, and 1000 work income
- **And** a retirement age of 65
- **And** an ISA annual limit of 100000
- **When** I run a pension-to-ISA proactive simulation with maximize couple ISA for 1 year
- **Then** taxable pension withdrawals should exceed the basic rate limit

#### 30. Scenario: Pension-to-ISA proactive maximize enters additional rate band
- **Given** a working person aged 60 with 2000000 pension, 0 ISA, and 1000 work income
- **And** a retirement age of 65
- **And** an ISA annual limit of 200000
- **When** I run a pension-to-ISA proactive simulation with maximize couple ISA for 1 year
- **Then** taxable pension withdrawals should exceed the additional rate threshold

### Depletion Mode

#### 31. Scenario: Depletion mode calculates sustainable income
- **Given** a person with 600000 total savings
- **And** simulation to age 90
- **When** I run depletion mode
- **Then** a sustainable income should be calculated
- **And** the funds should deplete near age 90

### State Pension

#### 32. Scenario: State pension starts at state pension age
- **Given** a person with state pension age 67
- **When** they reach age 67 in the simulation
- **Then** they should receive state pension
- **And** net withdrawal needs should reduce

### Couple Optimization

#### 33. Scenario: Couple uses both personal allowances
- **Given** a couple with:

| Person | Pension | ISA |
| --- | --- | --- |
| Person1 | 400000 | 50000 |
| Person2 | 200000 | 80000 |

- **When** I run a simulation with tax optimization
- **Then** both personal allowances should be used
- **And** total tax should be minimized

### Mortgage Integration

#### 34. Scenario: Mortgage payment increases required income
- **Given** a monthly income requirement of 2500
- **And** a monthly mortgage payment of 1000
- **When** I calculate total monthly requirement
- **Then** it should be 3500

### LISA

#### 35. Scenario: LISA contribution receives 25% bonus
- **Given** a LISA contribution of 4000
- **When** the bonus is calculated
- **Then** the total LISA increase should be 5000

#### 36. Scenario: ISA contribution auto-allocates to LISA when eligible
- **Given** a working person aged 30 with 10000 annual ISA contribution
- **And** LISA opt-out is disabled
- **When** I run simulation for 1 year
- **Then** 4000 should go to LISA with 1000 bonus
- **And** 6000 should go to regular ISA

#### 37. Scenario: ISA contribution goes entirely to ISA when LISA opted out
- **Given** a working person aged 30 with 10000 annual ISA contribution
- **And** LISA opt-out is enabled
- **When** I run simulation for 1 year
- **Then** 0 should go to LISA
- **And** 10000 should go to regular ISA

#### 38. Scenario: ISA contribution goes entirely to ISA when over LISA age limit
- **Given** a working person aged 55 with 10000 annual ISA contribution
- **And** LISA opt-out is disabled
- **When** I run simulation for 1 year
- **Then** 0 should go to LISA
- **And** 10000 should go to regular ISA

### Fund Depletion Detection

#### 39. Scenario: Detect when funds run out
- **Given** a person with 100000 total savings
- **And** an annual income requirement of 50000
- **And** no investment growth
- **When** I run simulation
- **Then** funds should run out within 3 years
- **And** the run out year should be recorded

[Back to BDD index](UKPensionPlanner-BDD)
