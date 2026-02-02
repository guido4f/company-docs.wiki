# Mortgage Payoff

Auto-generated from executable BDD scenarios for UK Pension Planner.

Source: `src/__tests__/bdd/mortgage-payoff.feature`

## User intent
- As a user with a mortgage
- I want the mortgage to be paid off correctly
- So that the outstanding balance is debited from the correct account at the right time

## Scenarios

### Mortgage Payoff Timing - Single Person

#### 1. Scenario Outline: Mortgage paid off at correct time for single person
- **Given** a simulation starting in 2025
- **And** a person "Person1" with <pension> pension and <isa> ISA
- **And** a mortgage with natural end year <naturalEnd> and early payoff year <earlyPayoff>
- **And** an outstanding mortgage balance of <mortgageBalance>
- **And** an annual income requirement of 24000
- **When** I run a simulation with <drawdownOrder> drawdown and <mortgageOption> mortgage option
- **Then** the mortgage should be paid off in year <expectedPayoffYear>
- **And** the mortgage cost in year <expectedPayoffYear> should equal the outstanding balance

**Examples**

| pension | isa | mortgageBalance | naturalEnd | earlyPayoff | drawdownOrder | mortgageOption | expectedPayoffYear |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 500000 | 100000 | 150000 | 2030 | 2027 | SavingsFirst | Normal | 2030 |
| 500000 | 100000 | 150000 | 2030 | 2027 | SavingsFirst | Early | 2027 |
| 500000 | 100000 | 150000 | 2030 | 2027 | PensionFirst | Normal | 2030 |
| 500000 | 100000 | 150000 | 2030 | 2027 | PensionFirst | Early | 2027 |
| 500000 | 100000 | 150000 | 2030 | 2027 | TaxOptimized | Normal | 2030 |
| 500000 | 100000 | 150000 | 2030 | 2027 | TaxOptimized | Early | 2027 |
| 500000 | 100000 | 150000 | 2030 | 2027 | TaxOptimized | Extended | 2040 |

### PCLS Mortgage Payoff - Uses 25% Tax-Free Lump Sum

#### 2. Scenario: PCLS mortgage payoff debits pension tax-free portion
- **Given** a simulation starting in 2025
- **And** a person "Person1" with 500000 pension and 100000 ISA
- **And** pension access age of 55
- **And** a mortgage with natural end year 2030 and early payoff year 2027
- **And** an outstanding mortgage balance of 100000
- **And** an annual income requirement of 24000
- **When** I run a simulation with TaxOptimized drawdown and PCLSPayoff mortgage option
- **Then** the mortgage should be paid off in year 2027
- **And** the tax-free pension withdrawal in year 2027 should be at least 100000
- **And** Person1 should have PCLS taken flag set to true

### ISA-First Drawdown - Mortgage Paid from ISA

#### 3. Scenario Outline: SavingsFirst drawdown pays mortgage from ISA
- **Given** a simulation starting in 2025
- **And** a person "Person1" with <pension> pension and <isa> ISA
- **And** a mortgage with natural end year 2030 and early payoff year 2027
- **And** an outstanding mortgage balance of <mortgageBalance>
- **And** an annual income requirement of 24000
- **When** I run a simulation with SavingsFirst drawdown and <mortgageOption> mortgage option
- **Then** the mortgage should be paid off in year <expectedPayoffYear>
- **And** the ISA balance should decrease by approximately <mortgageBalance> in year <expectedPayoffYear>

**Examples**

| pension | isa | mortgageBalance | mortgageOption | expectedPayoffYear |
| --- | --- | --- | --- | --- |
| 500000 | 200000 | 100000 | Normal | 2030 |
| 500000 | 200000 | 100000 | Early | 2027 |

### Pension-First Drawdown - Mortgage Paid from Pension

#### 4. Scenario Outline: PensionFirst drawdown pays mortgage from pension
- **Given** a simulation starting in 2025
- **And** a person "Person1" with <pension> pension and <isa> ISA
- **And** a mortgage with natural end year 2030 and early payoff year 2027
- **And** an outstanding mortgage balance of <mortgageBalance>
- **And** an annual income requirement of 24000
- **When** I run a simulation with PensionFirst drawdown and <mortgageOption> mortgage option
- **Then** the mortgage should be paid off in year <expectedPayoffYear>
- **And** the pension withdrawal in year <expectedPayoffYear> should cover the mortgage cost

**Examples**

| pension | isa | mortgageBalance | mortgageOption | expectedPayoffYear |
| --- | --- | --- | --- | --- |
| 500000 | 100000 | 100000 | Normal | 2030 |
| 500000 | 100000 | 100000 | Early | 2027 |

### Couple Scenarios - Mortgage Paid from Combined Funds

#### 5. Scenario: Couple pays mortgage from combined funds with TaxOptimized
- **Given** a simulation starting in 2025
- **And** a couple with:

| Person | Pension | ISA |
| --- | --- | --- |
| Person1 | 400000 | 50000 |
| Person2 | 300000 | 80000 |

- **And** both persons have pension access age of 55
- **And** a mortgage with natural end year 2030 and early payoff year 2027
- **And** an outstanding mortgage balance of 150000
- **And** an annual income requirement of 36000
- **When** I run a simulation with TaxOptimized drawdown and Early mortgage option
- **Then** the mortgage should be paid off in year 2027
- **And** the total withdrawals in year 2027 should cover income plus mortgage

#### 6. Scenario: Couple PCLS payoff uses Person1 pension first
- **Given** a simulation starting in 2025
- **And** a couple with:

| Person | Pension | ISA |
| --- | --- | --- |
| Person1 | 600000 | 50000 |
| Person2 | 200000 | 50000 |

- **And** both persons have pension access age of 55
- **And** a mortgage with natural end year 2030 and early payoff year 2027
- **And** an outstanding mortgage balance of 120000
- **And** an annual income requirement of 30000
- **When** I run a simulation with TaxOptimized drawdown and PCLSPayoff mortgage option
- **Then** the mortgage should be paid off in year 2027
- **And** Person1 should have PCLS taken flag set to true

### Mortgage Balance Verification

#### 7. Scenario: Mortgage balance goes to zero after payoff year
- **Given** a simulation starting in 2025
- **And** a person "Person1" with 500000 pension and 100000 ISA
- **And** a mortgage with natural end year 2028 and early payoff year 2027
- **And** an outstanding mortgage balance of 80000
- **And** an annual income requirement of 24000
- **When** I run a simulation with TaxOptimized drawdown and Normal mortgage option
- **Then** the mortgage should be paid off in year 2028
- **And** the mortgage cost in years after 2028 should be zero

#### 8. Scenario: Extended mortgage delays payoff by 10 years
- **Given** a simulation starting in 2025
- **And** a person "Person1" with 500000 pension and 100000 ISA
- **And** a mortgage with natural end year 2030 and early payoff year 2027
- **And** an outstanding mortgage balance of 100000
- **And** an annual income requirement of 24000
- **When** I run a simulation with TaxOptimized drawdown and Extended mortgage option
- **Then** the mortgage should be paid off in year 2040
- **And** the mortgage cost in year 2040 should equal the outstanding balance

### Edge Cases

#### 9. Scenario: Large mortgage requires multiple funding sources
- **Given** a simulation starting in 2025
- **And** a person "Person1" with 300000 pension and 50000 ISA
- **And** a mortgage with natural end year 2027 and early payoff year 2027
- **And** an outstanding mortgage balance of 200000
- **And** an annual income requirement of 24000
- **When** I run a simulation with TaxOptimized drawdown and Normal mortgage option
- **Then** the mortgage should be paid off in year 2027
- **And** the total withdrawals in year 2027 should cover income plus mortgage

#### 10. Scenario: Mortgage payoff when pension access is delayed
- **Given** a simulation starting in 2025
- **And** a person "Person1" with 500000 pension and 150000 ISA
- **And** pension access age of 57
- **And** a mortgage with natural end year 2026 and early payoff year 2026
- **And** an outstanding mortgage balance of 100000
- **And** an annual income requirement of 24000
- **When** I run a simulation with TaxOptimized drawdown and Normal mortgage option starting at age 55
- **Then** the mortgage should be paid off in year 2026
- **And** the ISA should fund the mortgage in year 2026 since pension is not accessible

[Back to BDD index](UKPensionPlanner-BDD)
