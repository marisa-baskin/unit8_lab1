# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Marisa Baskin

## GitHub Repository URL
https://github.com/marisa-baskin/unit8_lab1

---

# Commit 1: Initial Commit

## What did you include in this commit?

- Initial commit: BuggyProgram starter with JUnit tests

## What was the purpose of this commit?

- Represents the baseline of this project

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?

- testGrades()
- testEdges()

## What was the issue in the code?

- Producing output that was not expected

## What change did you make to fix it?

- Swapped the "Exceeds" and "Meets" outputs 
- Changed the parameters to be greater than or equals

## How did the tests help guide your fix?

- It showed me which outputs were expected in the parameters of the score inputs

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?

- testSumEvenNumbers()
- testOddNumbers()
- testEmpty()

## What was the issue in the code?

- There was an error because for loop was trying to access an out of range array element
- The output was one higher than expected output

## What change did you make to fix it?

- changed for loop to iterate through index 0 through values.length - 1
- changed sum to initially equal 0 instead of 1

## How did the tests help guide your fix?

- the range error was obvious from the error itself
- the fact that the outputs were consistently over by 1 was a clue that it was in the initialized integer 

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
-

## What was the issue in the code?
-

## What change did you make to fix it?
-

## How did the tests help guide your fix?
-

---

# Overall Reflection

## Which task was the easiest to fix? Why?
-

## Which task was the most difficult? Why?
-

## How did Git help you track your progress through the debugging process?
-

## Why is it important to make small, frequent commits when debugging code?
-

## What did you learn about using JUnit tests to guide debugging?
-

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
-

## Why is it useful to document your work after completing a programming task?
-