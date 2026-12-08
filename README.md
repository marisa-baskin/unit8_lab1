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

- testSumRangeReverseOrder()

## What was the issue in the code?

- the programmer did not account for the possibility that the start could be greater than the end

## What change did you make to fix it?

- check if the start is less than/equal to end or start is greater than end, then iterate the correct way based on the comparison

## How did the tests help guide your fix?

- the fact that only the one test that had the start greater than the end told me that it was an iteration order logic error

---

# Overall Reflection

## Which task was the easiest to fix? Why?

- task 3 was easiest to fix because there was only one test that failed, and it was pretty straight-forward to fix

## Which task was the most difficult? Why?

- task 1 was most difficult because I had to use the edge tests to determine the desired parameters and combinations of logic errors stacked, causing domino-like issues throughout program

## How did Git help you track your progress through the debugging process?

- it provided a visual representation of the progress I was making

## Why is it important to make small, frequent commits when debugging code?

- if I encounter an error, I can backlog until I find the cause of the error

## What did you learn about using JUnit tests to guide debugging?

- JUnit tests can incrementally test code in little chunks at a time and making commits each time you modify that chunk of code based on the results of the test keeps a record and a recovery for the changes you make

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?

- Add final reflection

## Why is it useful to document your work after completing a programming task?

- it shows the changes you made and why you made them for clarity and recoverability 