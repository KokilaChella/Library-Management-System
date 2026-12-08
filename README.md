# Library-Management-System

A college library records books and members on paper. The librarian needs a program that issues and returns books, enforces the borrowing rules and calculates late fines.

# Features to build
1.	Add, list and search books by title or author.
2.	Register members of two types: Student and Staff.
3.	Issue a book to a member and return it.
4.	Calculate the fine when a book is returned late.
5.	Show a member's borrowed books and the list of available books.
6.	Save books and members to a file and load them when the program starts.

# Rules
•	A student can hold 2 books at a time and a staff member can hold 5.
•	A book that is already issued cannot be issued again.
•	Books are due 7 days after they are issued. The fine is Rs 2 for every day late. Staff pay no fine.
•	An unknown book title or an unknown member must give a clear error message, not a crash.

# Suggested structure
•	Classes: Book, Member, Student (inherits Member), Staff (inherits Member), Library.
•	Add __str__ to Book and Member, and a class attribute that counts how many books exist.
•	Keep the classes in library.py and the menu in main.py.

# Sample data
Books: Python, SQL, Maths, Data Science.   Members: Asha (Student), Dev (Staff).
Day 1   Asha issues Python and SQL
Day 2   Asha issues Maths            -> refused (limit is 2)
Day 2   Dev issues Python            -> refused (already issued)
Day 12  Asha returns Python
Day 12  Asha issues Maths
Day 14  Asha returns SQL

Expected result for the sample
Fine for Python : Rs 8     (issued day 1, due day 8, 4 days late)
Fine for SQL    : Rs 12    (6 days late)
Total fines     : Rs 20
Available books : Python, SQL, Data Science   (Maths is with Asha)
