# Week 0: Python, NumPy and Matplotlib

Before starting the actual project, you should be equipped with basic Python, NumPy and Matplotlib knowledge, which will be used throughout the project ahead.

## Resources
  Use either the following resources or the notes given below
- Python: [CS50P (Harvard)](https://cs50.harvard.edu/python/), lectures 0–3 and 8 (Object-Oriented Programming)
- NumPy + Matplotlib: [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html)

## Notes on Python, NumPy and Matplotlib

1. [Python basics](python-tutorial.ipynb)
2. [Object-Oriented Programming](oop-tutorial.ipynb)
3. [NumPy](numpy-tutorial.ipynb)
4. [Matplotlib](matplotlib-tutorial.ipynb)

## Task: Spider-Man: Blackout

Open [`spiderman_blackout.ipynb`](spiderman_blackout.ipynb), read the story, and fill in every `TODO`. There are a total of 9 tasks with 1 bonus task. Each task itself is pretty simple to code, the entire exercise won't take very long, and it is good practice for whatever you have learned.

- Section 1: classes + basic NumPy
- Section 2: plotting with Matplotlib
- Section 3: NumPy without any loops
- Section 4: Bonus

To run the task:
- Uncomment the self-checks in the second-last cell as you finish each TODO, then run all the cells.

## Task: Cube and Timing

Open [`cube_and_timing.ipynb`](cube_and_timing.ipynb). This is where the actual project starts. You will build the 2×2 Rubik's Cube that our agent learns on, and measure how fast your own fingers do each move.

You can finish this task any time until the end of Week 1.

- Part A: the cube
  - Exercise 1: write the R and F moves using the sticker diagram
  - Exercise 2: fill in the `Cube2x2` class (make a solved cube, do moves, check if it is solved, scramble it)
- Part B: timing your fingers
  - Time yourself doing each move with a phone stopwatch and fill in your times
  - Exercise 3: write `summarize` and `sample_time`

What you need from the notes above:
- Python basics: strings, loops, lists, dictionaries and tuples
- OOP: classes, `__init__` and `self`
- NumPy: fancy indexing (section 7) and random numbers (section 14)

For Part B you need a 2×2 (a 3×3 also works) and a stopwatch. No cube? Leave `USE_DEFAULT = True` in the notebook to use the example timings.

To run the task:
- Run the setup cell first. You don't need to read or change it.
- After each exercise, run the check cell below it. If all the checks pass, move on.