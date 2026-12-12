# Prime Number Checker (Python)

A Python command-line program that checks whether an integer is prime.

## How It Works

1. Prompts the user to enter an integer.
2. Returns **not prime** for numbers less than or equal to 1.
3. Checks for divisors from `2` up to the integer square root of the number using `math.isqrt()`.
4. Stops immediately if a divisor is found.
5. If no divisors are found, the number is classified as **prime**.

## Usage

Requires Python 3.

Run the script:

```bash
python primecheck.py
```

## Example

```text
Enter a number: 17
17 is a prime number

Enter a number: 21
21 is not a prime number

Enter a number: 0
0 is not a prime number

Enter a number: -5
-5 is not a prime number

Enter a number: 1
1 is not a prime number
```

## Technical Details

- **Input validation:** Handles invalid integer input.
- **Edge cases:** Correctly handles zero, negative numbers, and 1.
- **Optimization:** Uses `math.isqrt()` to limit divisor checks to the square root of the input.
- **Early termination:** Stops checking as soon as a divisor is found.
- **Time complexity:** O(√n).
