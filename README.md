# Awesome UK PAYE & Salary Resources [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated reference for UK employees and employers covering PAYE income tax bands, National Insurance contributions, ISA allowances, pension auto-enrolment, and after-tax salary calculations for 2025/26. All figures cite HMRC or official UK government sources.

---

## Contents

- [2025/26 Income Tax Bands](#202526-income-tax-bands)
- [Personal Allowance & Tapering](#personal-allowance--tapering)
- [National Insurance Contributions](#national-insurance-contributions)
- [Scottish Income Tax Rates](#scottish-income-tax-rates)
- [PAYE After-Tax Salary Examples](#paye-after-tax-salary-examples)
- [ISA Allowances & Types](#isa-allowances--types)
- [Pension Auto-Enrolment](#pension-auto-enrolment)
- [Student Loan Repayment Plans](#student-loan-repayment-plans)
- [Python Implementations](#python-implementations)
- [Tax Code Reference](#tax-code-reference)
- [Benefits in Kind (BIK)](#benefits-in-kind-bik)
- [See Also](#see-also)
- [Official Sources](#official-sources)

---

## 2025/26 Income Tax Bands

Tax year: **6 April 2025 – 5 April 2026** (England, Wales, Northern Ireland)

| Band | Taxable Income | Rate |
|------|---------------|------|
| Personal Allowance | Up to £12,570 | 0% |
| Basic Rate | £12,571 – £50,270 | 20% |
| Higher Rate | £50,271 – £125,140 | 40% |
| Additional Rate | Over £125,140 | 45% |

> **Source:** [HMRC Income Tax rates and Personal Allowances](https://www.gov.uk/income-tax-rates)

### Key Thresholds

| Threshold | 2025/26 | 2024/25 |
|-----------|---------|---------|
| Personal Allowance | £12,570 | £12,570 |
| Basic rate limit | £50,270 | £50,270 |
| Higher rate threshold | £50,270 | £50,270 |
| Additional rate threshold | £125,140 | £125,140 |
| Marriage Allowance transfer | £1,260 | £1,260 |
| Blind Person's Allowance | £3,070 | £2,870 |

> Personal Allowance and basic rate limit have been **frozen since April 2021** through April 2028, creating fiscal drag as wages rise.

---

## Personal Allowance & Tapering

The Personal Allowance is reduced by £1 for every £2 of adjusted net income over **£100,000**:

```
Adjusted Net Income > £100,000:
  Reduction = (Adjusted Net Income - £100,000) / 2
  Effective PA = max(0, £12,570 - Reduction)

PA = £0 when income ≥ £125,140
```

This creates an **effective 60% marginal rate** between £100,000–£125,140:

| Income Range | Effective Marginal Rate |
|-------------|------------------------|
| Up to £12,570 | 0% |
| £12,570 – £50,270 | 20% |
| £50,270 – £100,000 | 40% |
| **£100,000 – £125,140** | **60%** (40% tax + 1% PA taper × 40%) |
| Over £125,140 | 45% |

**Mitigation strategy:** Pension contributions or Gift Aid donations reduce adjusted net income below £100,000, restoring the Personal Allowance.

> **Source:** [HMRC Personal Allowance taper](https://www.gov.uk/income-tax-rates/income-over-100000)

---

## National Insurance Contributions

### Class 1 — Employee NIC (2025/26)

| Threshold | Weekly | Monthly | Annual |
|-----------|--------|---------|--------|
| Lower Earnings Limit (LEL) | £125 | £542 | £6,500 |
| Primary Threshold (PT) | £242 | £1,048 | £12,570 |
| Upper Earnings Limit (UEL) | £967 | £4,189 | £50,270 |

| Earnings | Employee Rate |
|----------|--------------|
| Below PT | 0% (protects State Pension entitlement if above LEL) |
| PT to UEL | **8%** |
| Above UEL | **2%** |

### Class 1 — Employer NIC (2025/26)

| Threshold | Annual |
|-----------|--------|
| Secondary Threshold (ST) | £5,000 *(reduced from £9,100 — effective April 2025)* |

| Earnings | Employer Rate |
|----------|--------------|
| Below ST | 0% |
| ST and above | **15%** *(increased from 13.8% — effective April 2025)* |

> **Source:** [HMRC National Insurance rates and categories](https://www.gov.uk/national-insurance/how-much-you-pay) · [Autumn Budget 2024 — employer NIC changes](https://www.gov.uk/government/publications/autumn-budget-2024)

### Class 2 & Class 4 — Self-Employed NIC

| Class | 2025/26 Rate | Threshold |
|-------|-------------|-----------|
| Class 2 | £0/week (abolished April 2024) | — |
| Class 4 — lower | **6%** | £12,570 – £50,270 |
| Class 4 — upper | **2%** | Above £50,270 |

> Class 2 NIC was abolished from 6 April 2024. Self-employed individuals with profits above the Small Profits Threshold (£6,725) still receive State Pension credits.

### Employment Allowance

Employers can reduce their Class 1 NIC liability by up to **£10,500/year** (2025/26, up from £5,000). Not available to sole directors with no other employees or employers with NIC bill > £100,000 in prior year.

---

## Scottish Income Tax Rates

Scotland sets its own income tax rates (excluding savings and dividend income) via the Scotland Act 2016.

| Band | Taxable Income | Rate |
|------|---------------|------|
| Starter Rate | £12,571 – £15,397 | 19% |
| Basic Rate | £15,398 – £27,491 | 20% |
| Intermediate Rate | £27,492 – £43,662 | 21% |
| Higher Rate | £43,663 – £75,000 | 42% |
| Advanced Rate | £75,001 – £125,140 | 45% |
| Top Rate | Over £125,140 | 48% |

> NIC rates are **UK-wide** — Scottish taxpayers pay the same NIC as England/Wales employees.

> **Source:** [Scottish Government — Income Tax](https://www.gov.scot/policies/income-tax/)

---

## PAYE After-Tax Salary Examples

**England / Wales — 2025/26** (Standard tax code 1257L, no pension, no student loan)

| Gross Salary | Income Tax | Employee NIC | Net Take-Home | Effective Tax Rate |
|-------------|-----------|-------------|---------------|-------------------|
| £20,000 | £1,486 | £598 | £17,916 | 10.4% |
| £30,000 | £3,486 | £1,398 | £25,116 | 16.3% |
| £40,000 | £5,486 | £2,198 | £32,316 | 19.2% |
| £50,000 | £7,486 | £2,998 | £39,516 | 21.0% |
| £60,000 | £11,432 | £3,195 | £45,373 | 24.4% |
| £75,000 | £17,432 | £3,495 | £54,073 | 27.9% |
| £100,000 | £27,432 | £3,995 | £68,573 | 31.4% |
| £125,000 | £42,432 | £4,495 | £78,073 | 37.5% |
| £150,000 | £53,807 | £4,745 | £91,448 | 39.0% |

---

## ISA Allowances & Types

The **£20,000 annual ISA allowance** applies across all ISA types combined.

| ISA Type | Annual Limit | Who Can Use | Key Feature |
|----------|-------------|-------------|-------------|
| **Cash ISA** | £20,000 | 18+ | Tax-free interest |
| **Stocks & Shares ISA** | £20,000 | 18+ | Tax-free growth & dividends |
| **Innovative Finance ISA** | £20,000 | 18+ | P2P loans; higher risk |
| **Lifetime ISA (LISA)** | £4,000 | 18–39 | 25% government bonus (max £1,000/yr); penalty for non-qualifying withdrawals |
| **Junior ISA (JISA)** | £9,000 | Under 18 | Locked until 18 |

> **Source:** [HMRC Individual Savings Accounts](https://www.gov.uk/individual-savings-accounts)

### LISA Rules

- Open between ages **18–39**; contribute until age 50
- 25% government bonus on contributions (effectively 25p per £1)
- Penalty for non-qualifying withdrawals: **25%** of withdrawal amount (effectively loses the bonus + 6.25% of own contributions)
- Qualifying withdrawals: first home purchase (up to £450,000) or age 60+

---

## Pension Auto-Enrolment

**Minimum contributions 2025/26:**

| Contribution Type | Minimum % of Qualifying Earnings |
|-------------------|----------------------------------|
| Employer | 3% |
| Employee | 5% |
| **Total** | **8%** |

**Qualifying Earnings Band (2025/26):**
- Lower limit: £6,240/year
- Upper limit: £50,270/year

```
Qualifying Earnings = min(Gross Pay, £50,270) - £6,240

Minimum Employee Contribution = Qualifying Earnings × 5%
Minimum Employer Contribution = Qualifying Earnings × 3%
```

> **Source:** [The Pensions Regulator — Automatic enrolment](https://www.thepensionsregulator.gov.uk/en/employers/new-to-automatic-enrolment)

### Annual Pension Allowance

| Allowance | 2025/26 |
|-----------|---------|
| Annual Allowance | £60,000 |
| Money Purchase Annual Allowance (MPAA) | £10,000 |
| Tapered Annual Allowance (threshold income) | £200,000 |
| Tapered Annual Allowance (adjusted income) | £260,000 |
| Minimum Tapered Allowance | £10,000 |

The Lifetime Allowance was **abolished from April 2024** (Finance Act 2024). Instead, two new lump sum allowances apply:
- **Lump Sum Allowance:** £268,275 (tax-free cash)
- **Lump Sum and Death Benefit Allowance:** £1,073,100

---

## Student Loan Repayment Plans

Repayments are collected via PAYE for employed borrowers.

| Plan | Income Threshold | Repayment Rate | Write-Off |
|------|-----------------|----------------|-----------|
| **Plan 1** (pre-2012) | £26,065/yr | 9% above threshold | Age 65 or 25 years |
| **Plan 2** (2012–2023) | £28,470/yr | 9% above threshold | 30 years |
| **Plan 4** (Scotland) | £31,395/yr | 9% above threshold | Age 65 or 30 years |
| **Plan 5** (from 2023/24) | £25,000/yr | 9% above threshold | 40 years |
| **Postgraduate Loan** | £21,000/yr | 6% above threshold | 30 years |

```
Annual Repayment = max(0, (Gross Income - Threshold) × 9%)

Example (Plan 2, £35,000 salary):
  Repayment = (£35,000 - £28,470) × 9% = £6,530 × 9% = £587/year = £48.92/month
```

> **Source:** [Student Loans Company — Repayment guidance](https://www.gov.uk/repaying-your-student-loan)

---

## Python Implementations

```python
from dataclasses import dataclass
from typing import Optional

# 2025/26 constants — Source: HMRC
PERSONAL_ALLOWANCE = 12_570
BASIC_RATE_LIMIT = 50_270
ADDITIONAL_RATE_THRESHOLD = 125_140
PA_TAPER_START = 100_000

BASIC_RATE = 0.20
HIGHER_RATE = 0.40
ADDITIONAL_RATE = 0.45

# NIC thresholds (annual)
NIC_PT = 12_570   # Primary Threshold
NIC_UEL = 50_270  # Upper Earnings Limit
NIC_ST = 5_000    # Secondary Threshold (employer, from Apr 2025)

NIC_EMPLOYEE_MAIN = 0.08   # PT to UEL
NIC_EMPLOYEE_UPPER = 0.02  # Above UEL
NIC_EMPLOYER_MAIN = 0.15   # Above ST (from Apr 2025)


@dataclass
class PAYEResult:
    gross_salary: float
    personal_allowance: float
    taxable_income: float
    income_tax: float
    employee_nic: float
    employer_nic: float
    net_take_home: float
    effective_tax_rate: float     # (income_tax + employee_nic) / gross_salary
    marginal_income_tax_rate: float


def calculate_personal_allowance(adjusted_net_income: float) -> float:
    """
    Calculate Personal Allowance with taper for income > £100,000.
    Source: https://www.gov.uk/income-tax-rates/income-over-100000
    """
    if adjusted_net_income <= PA_TAPER_START:
        return PERSONAL_ALLOWANCE
    reduction = (adjusted_net_income - PA_TAPER_START) / 2
    return max(0.0, PERSONAL_ALLOWANCE - reduction)


def calculate_income_tax_england(
    gross_salary: float,
    pension_contribution: float = 0.0,
    gift_aid_donations: float = 0.0,
) -> tuple[float, float]:
    """
    Calculate England/Wales/NI income tax.
    pension_contribution and gift_aid_donations reduce adjusted net income.
    Returns (income_tax, marginal_rate).
    Source: https://www.gov.uk/income-tax-rates
    """
    adjusted_net = gross_salary - pension_contribution  # Gift Aid grossed up separately
    pa = calculate_personal_allowance(adjusted_net)
    taxable = max(0, gross_salary - pa - pension_contribution)

    tax = 0.0
    marginal = 0.0

    # Basic rate band: £0 – (£50,270 – PA)
    basic_band = max(0, BASIC_RATE_LIMIT - pa)
    if taxable > 0:
        in_basic = min(taxable, basic_band)
        tax += in_basic * BASIC_RATE
        marginal = BASIC_RATE

    # Higher rate band: £50,270 – £125,140
    if taxable > basic_band:
        in_higher = min(taxable - basic_band, ADDITIONAL_RATE_THRESHOLD - BASIC_RATE_LIMIT)
        tax += in_higher * HIGHER_RATE
        marginal = HIGHER_RATE

    # Additional rate: above £125,140
    if taxable > (ADDITIONAL_RATE_THRESHOLD - pa):
        in_additional = taxable - (ADDITIONAL_RATE_THRESHOLD - pa)
        tax += in_additional * ADDITIONAL_RATE
        marginal = ADDITIONAL_RATE

    return tax, marginal


def calculate_employee_nic(gross_salary: float) -> float:
    """
    Calculate Class 1 employee NIC.
    Source: https://www.gov.uk/national-insurance/how-much-you-pay
    """
    if gross_salary <= NIC_PT:
        return 0.0
    nic = 0.0
    # 8% on earnings between PT and UEL
    nic += (min(gross_salary, NIC_UEL) - NIC_PT) * NIC_EMPLOYEE_MAIN
    # 2% above UEL
    if gross_salary > NIC_UEL:
        nic += (gross_salary - NIC_UEL) * NIC_EMPLOYEE_UPPER
    return nic


def calculate_employer_nic(gross_salary: float) -> float:
    """
    Calculate Class 1 employer NIC (from April 2025: 15% above £5,000).
    Source: https://www.gov.uk/employers-national-insurance
    """
    if gross_salary <= NIC_ST:
        return 0.0
    return (gross_salary - NIC_ST) * NIC_EMPLOYER_MAIN


def calculate_paye(
    gross_salary: float,
    pension_contribution_pct: float = 0.0,
    student_loan_plan: Optional[int] = None,
    scottish_taxpayer: bool = False,
) -> PAYEResult:
    """
    Full PAYE take-home calculation for 2025/26.

    Args:
        gross_salary: Annual gross salary
        pension_contribution_pct: Employee pension contribution as decimal (e.g. 0.05 for 5%)
        student_loan_plan: 1, 2, 4, 5, or None
        scottish_taxpayer: Use Scottish income tax rates
    """
    pension_contribution = gross_salary * pension_contribution_pct
    pa = calculate_personal_allowance(gross_salary - pension_contribution)

    if scottish_taxpayer:
        income_tax, marginal = _calculate_income_tax_scotland(gross_salary, pension_contribution)
    else:
        income_tax, marginal = calculate_income_tax_england(gross_salary, pension_contribution)

    employee_nic = calculate_employee_nic(gross_salary)
    employer_nic = calculate_employer_nic(gross_salary)

    # Student loan
    student_loan = 0.0
    if student_loan_plan is not None:
        thresholds = {1: 26_065, 2: 28_470, 4: 31_395, 5: 25_000}
        threshold = thresholds.get(student_loan_plan, 28_470)
        if gross_salary > threshold:
            student_loan = (gross_salary - threshold) * 0.09

    net = gross_salary - income_tax - employee_nic - pension_contribution - student_loan

    return PAYEResult(
        gross_salary=gross_salary,
        personal_allowance=pa,
        taxable_income=max(0, gross_salary - pa - pension_contribution),
        income_tax=income_tax,
        employee_nic=employee_nic,
        employer_nic=employer_nic,
        net_take_home=net,
        effective_tax_rate=(income_tax + employee_nic) / gross_salary if gross_salary > 0 else 0,
        marginal_income_tax_rate=marginal,
    )


def _calculate_income_tax_scotland(gross: float, pension: float) -> tuple[float, float]:
    """Scottish income tax bands 2025/26."""
    adjusted = gross - pension
    pa = calculate_personal_allowance(adjusted)
    taxable = max(0, gross - pa - pension)

    # Scottish bands (income above PA)
    bands = [
        (15_397 - pa,  0.19),   # Starter
        (27_491 - pa,  0.20),   # Basic
        (43_662 - pa,  0.21),   # Intermediate
        (75_000 - pa,  0.42),   # Higher
        (125_140 - pa, 0.45),   # Advanced
        (float('inf'), 0.48),   # Top
    ]

    tax = 0.0
    marginal = 0.0
    prev = 0.0
    for upper, rate in bands:
        if taxable <= prev:
            break
        in_band = min(taxable, upper) - prev
        if in_band > 0:
            tax += in_band * rate
            marginal = rate
        prev = upper

    return tax, marginal


# --- Example output ---
if __name__ == '__main__':
    for salary in [25_000, 40_000, 60_000, 100_000, 130_000]:
        result = calculate_paye(salary, pension_contribution_pct=0.05)
        print(f"£{salary:>7,}  →  Tax: £{result.income_tax:>7,.0f}  "
              f"NIC: £{result.employee_nic:>6,.0f}  "
              f"Net: £{result.net_take_home:>7,.0f}  "
              f"Eff: {result.effective_tax_rate:.1%}")
```

---

## Tax Code Reference

The PAYE tax code tells an employer how much tax-free income an employee is entitled to.

| Code Format | Meaning |
|-------------|---------|
| **1257L** | Standard Personal Allowance (£12,570); most common code |
| **BR** | All income taxed at basic rate (20%); second job or pension |
| **D0** | All income taxed at higher rate (40%) |
| **D1** | All income taxed at additional rate (45%) |
| **NT** | No tax deducted |
| **0T** | No Personal Allowance; used when employer has no P45/P46 |
| **K prefix** | Negative allowance (deductions exceed allowances); e.g. K100 = £1,000 negative adjustment |
| **M / N suffix** | Marriage Allowance transfer (M = received 10%, N = transferred 10%) |
| **W1 / M1** | Week 1 / Month 1 basis — non-cumulative; used during tax year changes |

> **Source:** [HMRC Tax codes — what they mean](https://www.gov.uk/tax-codes/what-your-tax-code-means)

---

## Benefits in Kind (BIK)

Benefits provided by employers are generally taxable. The taxable value is added to salary for PAYE purposes.

| Benefit | Taxable Value | Notes |
|---------|--------------|-------|
| **Company car** | List price × CO₂ % factor | Electric cars: 3% in 2025/26; increases 1%/yr to 2028 |
| **Private medical insurance** | Employer premium paid | Class 1A NIC applies to employer (15%) |
| **Interest-free loans** | > £10,000: taxed at official rate (2.25% 2025/26) | Amounts ≤ £10,000 exempt |
| **Season ticket loan** | Exempt if ≤ £10,000 | Above: taxed as beneficial loan |
| **Childcare vouchers** | Exempt up to £55/week (£243/month) | Only pre-April 2018 schemes; Tax-Free Childcare replaces |
| **Cycle to Work** | Exempt | Salary sacrifice; bike + equipment ≤ £1,000 (higher for e-bikes) |
| **Working from home allowance** | £6/week exempt | HMRC flat rate; no receipts needed |
| **Pension contributions (employer)** | Exempt | Within Annual Allowance |

> **Source:** [HMRC Expenses and benefits A to Z](https://www.gov.uk/employer-reporting-expenses-benefits/overview)

---

## See Also

- **[TaxLogic UK Salary Tax Calculator](https://taxlogic.cc/tools/finance/uk-salary-tax-calculator)** — Calculate your 2025/26 PAYE take-home pay, NIC, and pension deductions in seconds. Supports Scottish tax rates and student loan plans.

---

## Official Sources

| Resource | URL |
|----------|-----|
| HMRC Income Tax rates & Personal Allowances | https://www.gov.uk/income-tax-rates |
| HMRC National Insurance rates | https://www.gov.uk/national-insurance/how-much-you-pay |
| Scottish Government — Income Tax | https://www.gov.scot/policies/income-tax/ |
| Individual Savings Accounts (ISAs) | https://www.gov.uk/individual-savings-accounts |
| The Pensions Regulator — Auto-Enrolment | https://www.thepensionsregulator.gov.uk/en/employers |
| Student Loans — Repayment | https://www.gov.uk/repaying-your-student-loan |
| HMRC Tax codes | https://www.gov.uk/tax-codes |
| Autumn Budget 2024 — Employer NIC changes | https://www.gov.uk/government/publications/autumn-budget-2024 |

---

## Contributing

Contributions welcome — open an issue or PR. All figures must cite an official HMRC or UK government source. No affiliate links.

## License

CC0 1.0 Universal — public domain dedication.
