# Assignment-1
#Module 2: Basic Python Concepts
**Line 1:** `# Task 1: Basic Mathematical Operations`
- This is a comment (starts with #) that describes what the program does.

**Line 4:** `num1 = float(input("Enter the first number: "))`
- `input()` displays the message in quotes and waits for the user to type something
- `float()` converts the user's input (which is text) into a decimal number
- `num1 =` stores this number in a variable named num1

**Line 7:** `num2 = float(input("Enter the second number: "))`
- Same as line 4, but stores the second number in variable num2

**Line 10:** `addition = num1 + num2`
- The `+` operator adds the two numbers together
- The result is stored in the variable `addition`

**Line 13:** `subtraction = num1 - num2`
- The `-` operator subtracts num2 from num1
- The result is stored in the variable `subtraction`

**Line 16:** `multiplication = num1 * num2`
- The `*` operator multiplies the two numbers
- The result is stored in the variable `multiplication`

**Line 19:** `if num2 != 0:`
- This checks if num2 is not equal to zero (using `!=` which means "not equal")
- This prevents division by zero, which would cause an error

**Line 20:** `division = num1 / num2`
- The `/` operator divides num1 by num2
- This line only runs if num2 is not zero

**Lines 21-22:** `else: division = "Cannot divide by zero"`
- If num2 is zero, we store an error message instead of attempting division

**Line 25:** `print("\n--- Results of Mathematical Operations ---")`
- `print()` displays text on the screen
- `\n` creates a blank line before the text for better formatting

**Lines 26-29:** The print statements with f-strings
- `f"..."` creates a formatted string where variables inside `{}` are replaced with their values
