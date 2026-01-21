# Simple Calculator

A lightweight Python calculator application that performs basic arithmetic operations.

## Features

- **Addition**: Add two numbers
- **Subtraction**: Subtract two numbers
- **Multiplication**: Multiply two numbers
- **Division**: Divide two numbers (with zero-division protection)

## Requirements

- Python 3.6 or higher

## Usage

Run the calculator:

```bash
python calculator.py
```

Follow the on-screen prompts to:
1. Select an operation (1-5)
2. Enter two numbers
3. View the result

## Example

```
================================================
Simple Calculator
================================================

Choose an operation:
1. Add
2. Subtract
3. Multiply
4. Divide
5. Exit

Enter choice (1/2/3/4/5): 1
Enter first number: 10
Enter second number: 5

10.0 + 5.0 = 15.0
```

## Project Structure

```
.
├── calculator.py     # Main calculator application
├── README.md         # Project documentation
└── .github/
    └── copilot-instructions.md
```

## Error Handling

- Prevents division by zero
- Validates user input
- Handles invalid menu choices gracefully
