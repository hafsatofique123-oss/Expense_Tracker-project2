# Expense Tracker (Python)

A simple command-line Expense Tracker built with Python. This project helps users record their daily expenses, view all recorded expenses, and calculate the total amount spent.

## Features

* Add new expenses
* View all expenses
* Calculate total expenses
* Simple menu-driven interface
* Beginner-friendly Python project

## How It Works

The application provides four options:

1. Add Expense
2. View Expenses
3. Total Expenses
4. Exit

Users can select an option by entering the corresponding number.

### Add Expense

Allows the user to enter:

* Expense name
* Expense amount

The expense is then stored in a list.

### View Expenses

Displays all recorded expenses along with their amounts.

### Total Expenses

Calculates and displays the total amount of all expenses entered by the user.

### Exit

Closes the application.

## Technologies Used

* Python 3
* Lists
* Loops
* Conditional Statements
* User Input

## Project Structure

```python
expenses = []       # Stores expense records

# Menu options
1. Add Expense
2. View Expenses
3. Total Expenses
4. Exit
```

## Example Output

```text
EXPENSE TRACKER

1. Add Expense
2. View Expenses
3. Total Expenses
4. Exit

Enter your choice: 1

Enter expense name: Food
Enter the amount: 500

Expense added successfully.

Enter your choice: 2

Your expenses:
Food : Rs. 500.0

Enter your choice: 3

Total expense: Rs. 500.0
```

## How to Run

1. Install Python 3.
2. Save the code in a file named `expense_tracker.py`.
3. Open Terminal or Command Prompt.
4. Run the program:

```bash
python expense_tracker.py
```

## Learning Concepts

This project helps beginners learn:

* Python Lists
* Loops (`while`)
* Conditional Statements (`if-elif-else`)
* User Input
* Data Storage
* Basic Calculations

## Future Improvements

* Store expenses in a file
* Categorize expenses (Food, Travel, Shopping, etc.)
* Add date and time for each expense
* Delete expenses
* Generate monthly expense reports

## License

This project is for educational purposes.
