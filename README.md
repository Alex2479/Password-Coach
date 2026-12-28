# Password Coach

A command-line tool that rates a password the way an attacker would try to guess it, and says how to make it stronger. It never shows, saves or sends a password.

**Built for:** Workora Cyber Security, Task 1 (Password Strength Checker)

![The tool running on the 21 practice passwords](screenshot.png)

## What it does

- Checks a password policy: minimum length, four character types, and no user name inside
- Shows the simple character-set estimate next to an attacker-based estimate
- Detects common words (including look-alike swaps such as `@` for `a`), sequences, repeats, keyboard rows, years and breached passwords
- Uses shortest-path search (`cheapest_cover`) to find the cheapest way to guess the whole password, in bits and in time
- Rates strength as Weak, Moderate, Strong or Exceptional, with up to four prioritized tips that never quote the password
- Rates a CSV file of practice passwords at once and saves a report with no passwords in it

## How strength is scored

- **Policy rules:** At least **12 characters**, with lowercase, uppercase, digit and symbol (a space counts as a symbol), plus no user name inside. Passphrases of **20 characters or more** skip the four character-type checks (aligned with NIST SP 800-63B).
- **Word and breach lists:** Checks against `data/common-words.txt` (455 made-up practice words) and `data/breached-sample.txt`. Any password on the breach list is always rated **Weak**, whatever its bit score.
- **Entropy and classes:** Guesses are counted in bits ($\log_2$ of guesses) and mapped to **Weak** (under 40 bits), **Moderate** (40–59), **Strong** (60–79) and **Exceptional** (80+).
- **Attack speed estimates:** Offline guessing assumes 100 billion guesses/second (one GPU against a fast hash such as MD5). Online guessing assumes 20 guesses/hour with a lockout (15 minutes after 5 wrong tries).

## Run it

1. Install Python 3.10 or newer (standard library only; nothing to install).
2. Rate a password interactively: `python coach.py` (nothing shows as you type).
3. Include a user name check: `python coach.py --user yourname`.
4. Rate the practice passwords: `python coach.py --file data/practice-passwords.csv`.
5. Save a password-free CSV report: `python coach.py --file data/practice-passwords.csv --report results.csv`.
6. Run the automated checks: `python check.py`.

## How I checked it

- `python check.py` passed **15 of 15 checks**.
- `python coach.py --file data/practice-passwords.csv` rated all 21 practice passwords (**16 Weak, 2 Moderate, 1 Strong, 2 Exceptional**), showing sharp gaps against naive meters—for example, *Look-alike swaps* scored **10.1 bits** (vs. **78.8** naive) and *City and year* scored **17.7 bits** (vs. **72.3** naive) even when passing or nearly passing the policy, while *Random, 16 characters* reached **Strong (70.4 bits, 487 years offline)** and *Four plain words* reached **Exceptional (98.9 bits, over a million years offline)**.
- Tested interactively by hand with made-up inputs only: confirmed hidden typing, empty input prints `Nothing typed.`, `--user` flags a password containing the user name, look-alike swaps stay Weak despite meeting every policy rule, breached passwords put the breach warning first, and exported CSV reports contain zero passwords.

![Automated check output showing 15 of 15 checks passed](screenshot-checks.png)

## Use it responsibly

Test only your own passwords and the practice files. The tool never prints, saves or sends a password, and the practice lists in `data/` are made up. A strength rating is advice, not a promise—use a unique password for every account in a password manager.

## What this project taught me

Before building this, I mostly thought about password strength as checking length and mixing symbols, so it was eye-opening to see how easily a password that meets every policy rule can still fall in under 20 bits once common words, look-alike swaps and years are modelled. The hardest parts were handling sequence edge cases without mixing character types (like `789:`) while still catching overlapping runs (like `1234321`), and implementing `cheapest_cover()` as a shortest-path search instead of greedily grabbing the cheapest single match. Next, I would add Have I Been Pwned k-anonymity lookups (sending only the first 5 characters of a SHA-1 hash), a `--generate` passphrase option using Python's `secrets` module, and `--json` output for scripting.