Simple Command-Line Library Management System
This is a basic, object-oriented library management system built in Python. It allows users (represented by the Student class) to interact with the library (represented by the Library class) to view available books, borrow them, and return them.

Features
The application provides a simple, menu-driven interface with the following functionalities:

List all the books: Displays all currently available books in the library's inventory.

Request a book (Borrow): Allows a user to borrow a book, removing it from the available list.

Add/Return a book: Allows a user to return a previously borrowed book, making it available again.

Exit: Closes the application.

Getting Started
Prerequisites
You only need Python 3 installed on your system to run this script.

Running the Application
Save the provided code into a file named library_system.py.

Open your terminal or command prompt.

Navigate to the directory where you saved the file.

Run the script using the Python interpreter:

python library_system.py

Code Structure
The system uses two core classes:

Library Class
Handles the inventory of books and the main transactions.

__init__(self, listOfBooks): Initializes the library with a starting list of books.

displayAvailableBooks(self): Prints the list of books currently in the library.

borrowBook(self, bookName): Checks if the book is available. If yes, it issues the book to the user and removes it from the list.

returnBook(self, bookName): Adds the returned book back to the available list.

Student Class
Represents the user interacting with the system.

requestBook(self): Prompts the user to input the name of the book they wish to borrow.

returnBook(self): Prompts the user to input the name of the book they wish to return.

Execution (if __name__ == "__main__":)
The main execution block initializes the library with a list of books ("Algorithms", "Django", "Clrs", "Python Notes") and runs the infinite Central Library loop, presenting the interactive menu to the user.

Usage Example
When you run the script, you will see the following interactive menu:

 ====== Welcome to Central Library ======
 Please choose an option:
 1. List all the books
 2. Request a book
 3. Add/Return a book
 4. Exit the Library
 Enter a choice: 
