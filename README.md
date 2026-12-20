# 📘 Right-Aligned Number Triangle Pattern (Python)

## Number Pyramid Pattern in Python

A simple Python program that prints a right-aligned number pyramid pattern using nested `for` loops.

## Output

```text
    1
   1 2
  1 2 3
 1 2 3 4
1 2 3 4 5
```

## Code

```python
rows = 5

for i in range(1, rows + 1):
    print(" " * (rows - i), end=" ")

    for j in range(1, i + 1):
        print(j, end=" ")

    print()
```

## Concepts Used

- **Variables:** Stores the number of rows.
- **For Loop:** Repeats the printing process for each row.
- **Nested For Loop:** Prints numbers within each row.
- **Range():** Controls the number of iterations.
- **String Multiplication:** Adds spaces to align the pyramid.
- **Print():** Displays numbers and moves to the next line.

## How It Works

1. `rows = 5` defines the total number of rows.
2. The outer loop controls the number of rows.
3. `" " * (rows - i)` prints spaces to align the numbers.
4. The inner loop prints numbers from 1 up to the current row number.
5. The final `print()` moves the output to the next line.

## How to Run

1. Install Python on your system.
2. Save the code in a file named `number_pyramid.py`.
3. Open the terminal in the project directory.
4. Run the following command:

```bash
python number_pyramid.py
```

## Customization

You can change the number of rows by modifying the `rows` variable.

For example:

```python
rows = 7
```

This will print a pyramid with 7 rows instead of 5.

## Author

**Pranay Jadhao**

GitHub: [PRANAY-1234567](https://github.com/PRANAY-1234567)
