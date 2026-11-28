# Age Calculator

A command-line Python tool that takes your birthdate and tells you your exact age, your zodiac sign, how long you've been alive, and how many days until your next birthday.

## What it does

- Calculates your **exact age** in years, months, and days
- Tells you the **day of the week** you were born on
- Shows your **zodiac sign**
- Shows your **total time alive** in days, hours, and minutes
- Counts the **days until your next birthday**
- Validates input (rejects invalid dates and future birthdates)

## How to run

1. Make sure you have Python 3 installed (`python --version`)
2. Open a terminal in this folder and run: `python3 age_calculator.py`
3. Enter your birthdate when prompted, in `YYYY-MM-DD` format (e.g. `2000-02-29`)

## Features

- Input validation with `try/except` — bad formats and future dates are rejected and re-prompted
- Correct age math using an **anchor method**: it jumps forward in whole months from the birthdate (clamped at month-end), so the remaining day count can never go negative
- Proper **leap-year handling**, including Feb 29 birthdays in non-leap years
- Modular structure — each calculation lives in its own function

## How the age calculation works

The naive approach — subtracting day, month, and year separately — breaks when the current day is smaller than the birth day, or when months have different lengths.

This project instead uses an **anchor method**:

1. Convert the year/month difference into a total number of months
2. If that many months after birth would land in the future, subtract one month
3. Compute the **anchor** — the date you were exactly that many months old (your most recent "monthly birthday")
4. Years = total months // 12, Months = total months % 12, Days = today − anchor

Because the anchor is always on or before today, the day count can never be negative.

## Bugs fixed / improvements

- **Fixed the years/months/days calculation.** The original version subtracted the day values directly and added a previous month's days when the result was negative. This broke for edge cases (e.g. birthdate Jan 31, today Mar 1). Replaced with the `add_months` + `anchor` approach, which is correct for all dates.
- **Added `add_months()` helper** to move a date forward by whole months while clamping the day to the end of the target month (Jan 31 + 1 month → Feb 28).
- **Refactored into functions** (`get_birthdate`, `calculate_exact_age`, `zodiac_sign`, `total_time_alive`, `days_until_next_birthday`) with a `main()` entry point.
- **Added input validation** for invalid dates and future birthdates.

## Test cases

| Input birthdate | What it checks | Result |
|---|---|---|
| `2000-02-29` | Leap-day birthday; next-birthday fallback in non-leap years | Passed |
| `1999-01-31` | End-of-month clamp; no negative days | Passed |
| `2026-11-28` | Age 0y 0m 0d; "Today is your birthday!" message | Passed |
| `2029-01-28` | Future date rejected | Passed |
| `2010-06-15` | Normal case — all four outputs sane | Passed |

## What I learned

- How date arithmetic actually works (months don't have fixed lengths, leap years exist)
- Why subtracting raw day/month values fails, and how the anchor method fixes it
- Structuring a script into small, testable functions
- Basic input validation and error handling in Python

## Author

Gabriella Ifunanya Uzo-Obidiegwu — https://github.com/gabriellauzo