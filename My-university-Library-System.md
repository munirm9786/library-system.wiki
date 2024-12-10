The university library system I created is a Python application designed to manage books efficiently. This was created to handle a large selection of books, allowing users to search, add, sort and remove items. It uses hash maps and a merge sorting algorithm. The hash map is used for storage, and the merge sort algorithm is used for sorting based on specific attributes such as title.

# **Development process**
**REQUIREMENTS:**  

Add, search, remove, and sort books.
Handle large datasets efficiently.
**Design:**

Hash Map: Fast search and updates. Handles collisions using separate chaining.
Merge Sort: Sort books quickly, even for large collections.
Implementation:

Book Class: Stores book details (ISBN, title, author, year).
HashMap Class: Adds, searches, removes books.
Merge Sort Function: Sorts books by attributes like title or year.

Testing: to test all features

**ISSUES:**

Fixed an issue in remove_book that accidentally cleared entire buckets instead of removing a single book.

The = operator is used instead of == in the add_book method.
This results in a SyntaxError.

The buckets attribute in HashMap was not initialized correctly.
This caused a TypeError when attempting to access an index in None.

The base case in merge_sort checks for len(books) == 1 instead of len(books) <= 1.
This causes a recursion error for empty lists.
**FEATURES**
Hash Map:

Add, search, and remove books quickly.
Handles collisions efficiently.
Merge Sort:

Sorts books by title, author, or year.
Testing
**Test Cases:**

Add books with unique and duplicate ISBNs.
Search for books that exist and book that dont.
Remove books and confirm results.
Sort books by title, author, or year.
**Results:**

All features are working as expected.
this systems handles large datasets effectively.
