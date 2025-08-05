Simple Expense Tracker

A straightforward desktop application built with Python and Tkinter for tracking daily expenses. This tool provides a clean graphical user interface (GUI) to add, view, and delete expenses, which are persistently stored in a local text file.

Preview:

<img width="761" height="633" alt="Image" src="https://github.com/user-attachments/assets/3cd42d8f-3acb-46b8-8df8-343a8b86e1f9" />

Features:

Add Expenses: Quickly add new expenses with a specific date, category, and amount.
View All Expenses: See a clear, tabulated list of all recorded expenses.
Delete Expenses: Select and remove any expense from the list with a single click.
Calculate Total: Automatically calculates and displays the sum of all expenses.
Persistent Storage: All expense data is saved locally in an expenses.txt file, so your data is safe even after closing the application.
User-Friendly Interface: A simple and intuitive GUI that is easy to navigate.
Real-time Updates: The expense list and total are automatically refreshed after adding or deleting an entry.

Technologies Used:

Python 3: The core programming language for the application logic.
Tkinter: Python's standard GUI library, used to build the desktop interface.

Setup and Usage:
No external libraries are needed to run this application, as Tkinter is included with most Python installations.

Run the application:
python EXPENSETRACKER.py


How to Use:

Fill in the "Date," "Category," and "Amount" fields.
Click the "Add Expense" button to save the entry.
To delete an entry, select it from the list and click the "Delete Expense" button.
The total expense is displayed at the bottom and updates automatically.
File Structure
EXPENSETRACKER.py: The main Python script containing all the application code.
expenses.txt: A plain text file automatically created in the same directory to store your expense data. Each line represents an expense in the format: Date,Category,Amount.

License:
This project is open source and available to everyone.
