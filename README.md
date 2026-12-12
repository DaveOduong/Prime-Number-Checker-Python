# Prime Number Checker (Python)

A simple command-line script in Python that determines whether a given integer is a prime number.

## How It Works

1. Prompts the user to enter an integer (`num`).
2. Treats any number `<= 1` as **not prime** (by definition, prime numbers are integers greater than `1`).
3. Tests potential divisors `i` from `2` up to `math.isqrt(num)` (the integer square root of `num`):
   - If `num % i == 0`, `num` has a factor other than `1` and itself, so it is **not prime** and the loop stops early with `break`.
   - If no divisor is found, `num` is **prime**.

## Usage

Save the script as `prime_checker.py` and run it with Python 3:

```bash
python prime_checker.py
