# Password Coach

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-Standard%20Library%20Only-2ea44f)
![Checks](https://img.shields.io/badge/Automated%20Checks-15%2F15%20Passing-2ea44f)
![Policy](https://img.shields.io/badge/Policy-NIST%20SP%20800--63B%20Aligned-0969da)

A privacy-first command-line tool that evaluates password strength the way an attacker actually guesses it—using pattern detection and shortest-path entropy scoring—and returns prioritized advice without ever displaying, saving, or transmitting the password.

**Built for:** Workora Cyber Security Internship — Task 1 (Password Strength Checker)

![Password Coach evaluating the 21 practice passwords](screenshot.png)

## Key Features

- **NIST-aligned policy checks:** Enforces minimum length, four character types, and username exclusion, while exempting 20+ character passphrases from composition rules.
- **Attacker-based scoring vs. naive meters:** Compares a simple character-set estimate directly against a realistic guess-cost breakdown.
- **Pattern and breach detection:** Flags common words (including look-alike swaps such as `@` for `a`), keyboard rows, character sequences, repeats, years, and sample breached passwords.
- **Shortest-path entropy (`cheapest_cover`):** Evaluates overlapping pattern combinations to find the lowest-cost attack path rather than greedily picking a single match.
- **Safe, prioritized feedback:** Assigns `Weak`, `Moderate`, `Strong`, or `Exceptional` ratings with up to four ranked tips that never echo any part of the password.
- **Password-free batch reporting:** Rates CSV practice lists in one command and exports metrics and breakdowns with zero passwords included.

## How It Works

```mermaid
flowchart LR
    A["Hidden Input / CSV"] --> B["Policy Check"]
    A --> C["Pattern & List Detectors"]
    C --> D["cheapest_cover() Shortest Path"]
    D --> E["Bits, Guess Time & Rating"]
    B --> F["Prioritized Advice (No Leaks)"]
    E --> F
```

## How Strength Is Scored

- **Policy rules:** At least **12 characters** containing lowercase, uppercase, digit, and symbol (spaces count as symbols), with no username inside. Passphrases of **20 characters or more** skip the four character-type requirements (aligned with NIST SP 800-63B).
- **Word and breach lists:** Checks `data/common-words.txt` (455 made-up practice words) and `data/breached-sample.txt`. Any match on the breach list is rated **Weak** regardless of bit score.
- **Attack speed assumptions:**
  - **Offline:** 100 billion guesses/second (roughly one GPU cracking a fast hash such as MD5).
  - **Online:** 20 guesses/hour with lockout (15-minute delay after 5 failed attempts).

| Rating | Entropy (`log2` guesses) | Notes |
| :--- | :--- | :--- |
| **Weak** | 0–39 bits | Also assigned to any breach-list match |
| **Moderate** | 40–59 bits | Vulnerable to sustained offline cracking |
| **Strong** | 60–79 bits | Resistant to typical offline brute force |
| **Exceptional** | 80+ bits | Long random strings or multi-word passphrases |

## Repository Structure

| Path | Purpose |
| :--- | :--- |
| `coach.py` | CLI entry point, hidden input handling, table display, and password-free CSV export |
| `strength.py` | Policy checks, pattern detectors, `cheapest_cover()` shortest-path solver, and advice engine |
| `check.py` | Automated test suite (15 checks covering scoring, edge cases, and report privacy) |
| `data/` | Made-up practice files (`common-words.txt`, `breached-sample.txt`, `practice-passwords.csv`) |

## Quick Start

Requires **Python 3.10+** (standard library only—no `pip install` needed).

```bash

# Rate a password interactively (input stays hidden)
python coach.py

# Check that the password does not contain a username
python coach.py --user yourname

# Evaluate the 21 practice passwords
python coach.py --file data/practice-passwords.csv

# Export a password-free CSV report
python coach.py --file data/practice-passwords.csv --report results.csv

# Run the automated verification suite
python check.py
```

## Verification & Results

### Automated Checks

`python check.py` passes **15 of 15 checks**, covering list loading, policy enforcement, sequence/repeat edge cases, `cheapest_cover()` shortest-path behavior, rating thresholds, advice filtering, and password-free CSV exports.

![Automated check output showing 15 of 15 checks passed](screenshot-checks.png)

### Practice Dataset Highlights

Running `python coach.py --file data/practice-passwords.csv` scored all **21 practice passwords** (`16 Weak, 2 Moderate, 1 Strong, 2 Exceptional`). Selected rows from the exported CSV report show why simple character-set meters mislead users:

| Practice Case | Rating | Attacker Bits | Naive Bits | Offline Guess Time | Policy Problems | Breakdown |
| :--- | :--- | ---: | ---: | :--- | ---: | :--- |
| Look-alike swaps | Weak | 10.1 | 78.8 | instantly | 0 | `common word (8) + year (4)` |
| City and year | Weak | 17.7 | 72.3 | instantly | 1 | `common word (6) + random-looking (1) + year (4)` |
| Long but repetitive | Weak | 21.2 | 92.0 | instantly | 0 | `random-looking (1) + repeated character (11) + random-looking (2)` |
| Random, 12 lowercase | Moderate | 56.4 | 56.4 | 11 days | 3 | `random-looking (12)` |
| Random, 16 characters | Strong | 70.4 | 105.1 | 487 years | 0 | `random-looking (16)` |
| Four plain words | Exceptional | 98.9 | 135.3 | over a million years | 0 | `common word (4) + random-looking (19)` |

### Manual Testing (Made-Up Inputs Only)

- **Hidden input & empty handling:** Keystrokes stay invisible; pressing Enter immediately prints `Nothing typed.` without crashing.
- **Username detection:** `python coach.py --user student42` flagged a made-up input containing `student42` (`Weak`, 29 bits vs. 92 naive) with `Leave your user name out of your password.`
- **Look-alike swap resistance:** A made-up `P@ssw0rd2024`-style input passed every policy rule yet still scored **Weak** (10 bits vs. 79 naive), advising against common words, symbol swaps, and years.
- **Breach prioritization:** Breached practice inputs placed the breach-list warning first in the advice list.
- **Report privacy:** Inspected the exported CSV report directly and confirmed all 21 rows contain only labels, metrics, and breakdowns—no passwords.

## Responsible Use

Test only your own passwords and the included practice files. This tool never prints, saves, or sends user input, and the lists in `data/` are made up for training. A strength rating is guidance, not a guarantee—store unique passwords for every account in a password manager.

## Engineering Takeaways & Roadmap

Before building this project, password strength mostly felt like checking length and mixing character classes. Seeing a rule-compliant password drop below 20 bits once common words, look-alike swaps, and years are modeled made the security impact concrete. The trickiest engineering parts were preventing sequences from mixing character types (such as `789:`) while still catching overlapping runs (such as `1234321`), and implementing `cheapest_cover()` as a true shortest-path search instead of a greedy pass.
