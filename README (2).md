# Python Practice Programs

Two beginner-friendly Python programs that use lists, loops, and the `random` module.

## Contents

1. [Student Marks Analyzer](#1-student-marks-analyzer)
2. [Guess the Number Game](#2-guess-the-number-game)

## Requirements

- Python 3.6 or higher
- No external libraries needed (`random` is part of the standard library)

---

## 1. Student Marks Analyzer

Stores the names and marks of 10 students in two lists, then prints:

- The topper (highest marks)
- The lowest scorer
- The class average
- How many students scored above the average

### Code (`student_marks.py`)

```python
# Student Marks Analyzer

names = ["Aarav", "Diya", "Karthik", "Meera", "Rohan",
         "Priya", "Arjun", "Sneha", "Vikram", "Lakshmi"]
marks = [78, 92, 65, 88, 45, 73, 95, 58, 81, 69]

# Topper and lowest scorer
highest = max(marks)
lowest = min(marks)
topper = names[marks.index(highest)]
lowest_scorer = names[marks.index(lowest)]

# Class average
average = sum(marks) / len(marks)

# Count students above average
above_average = 0
for mark in marks:
    if mark > average:
        above_average += 1

# Display results
print("Student Marks")
print("-" * 25)
for i in range(len(names)):
    print(f"{names[i]:<10} {marks[i]:>3}")

print("-" * 25)
print(f"Topper         : {topper} ({highest})")
print(f"Lowest scorer  : {lowest_scorer} ({lowest})")
print(f"Class average  : {average:.2f}")
print(f"Above average  : {above_average} student(s)")
```

### Sample Output

```
Student Marks
-------------------------
Aarav       78
Diya        92
Karthik     65
Meera       88
Rohan       45
Priya       73
Arjun       95
Sneha       58
Vikram      81
Lakshmi     69
-------------------------
Topper         : Arjun (95)
Lowest scorer  : Rohan (45)
Class average  : 74.40
Above average  : 5 student(s)
```

### How it works

- `names` and `marks` are parallel lists: the mark at index `i` belongs to the student at index `i`.
- `max()` and `min()` find the highest and lowest marks, and `list.index()` finds the matching student name.
- The average is `sum(marks) / len(marks)`.
- A `for` loop counts the marks that are greater than the average.

> If two students share the top (or bottom) mark, `index()` returns the first one in the list.

---

## 2. Guess the Number Game

The computer picks a random number between 1 and 100. The player keeps guessing in a `while` loop, and the game replies **"Too high"** or **"Too low"** until the number is found. It then reports how many tries it took.

### Code (`guess_the_number.py`)

```python
# Guess the Number Game
import random

secret = random.randint(1, 100)
tries = 0
guess = None

print("Welcome to Guess the Number!")
print("I'm thinking of a number between 1 and 100.")

while guess != secret:
    try:
        guess = int(input("Enter your guess: "))
    except ValueError:
        print("Please enter a valid whole number.")
        continue

    tries += 1

    if guess > secret:
        print("Too high! Try again.")
    elif guess < secret:
        print("Too low! Try again.")
    else:
        print(f"Correct! The number was {secret}.")
        print(f"You guessed it in {tries} tries.")
```

### Sample Output

```
Welcome to Guess the Number!
I'm thinking of a number between 1 and 100.
Enter your guess: 50
Too low! Try again.
Enter your guess: 75
Too high! Try again.
Enter your guess: 62
Too low! Try again.
Enter your guess: 68
Correct! The number was 68.
You guessed it in 4 tries.
```

### How it works

- `random.randint(1, 100)` picks the secret number.
- The `while` loop runs until `guess` equals `secret`.
- Each valid guess increases the `tries` counter.
- `try/except` handles non-numeric input without crashing, and invalid entries are not counted as tries.

---

## How to Run

1. Save each program in its own file (`student_marks.py` and `guess_the_number.py`).
2. Open a terminal in that folder.
3. Run:

```bash
python student_marks.py
python guess_the_number.py
```

(Use `python3` instead of `python` if that is how Python is installed on your system.)

## Concepts Practiced

- Lists and parallel lists
- `max()`, `min()`, `sum()`, `len()`, `list.index()`
- `for` and `while` loops
- `if / elif / else`
- The `random` module
- Input validation with `try / except`
- f-string formatting

## License

Free to use for learning and practice.
