# The Mini Library Book & Reference Borrowing System 
Course : Software Engineering (901341) — Al al-Bayt University
College & Department: Prince Al Hussein bin Abdullah College for IT — Computer Science Department
Stage 3 : Software Implementation and Testing
Section : S1
Instructor Account : dromali123-lang
# Project Overview
The Mini Library Book & Reference Borrowing System is a web application
that supports the main library borrowing process. It has two user roles:

- Student: Registers and logs in, searches for books, submits a
  borrowing request containing one or more available books, and views
  current requests and active borrowings.

- Employee: Logs in, manages book records, reviews borrowing
  requests, approves or rejects requests, and processes book returns.

The application is implemented using PHP without a framework, with a
MySQL database, and is intended to run locally using XAMPP.

# Implemented MVP Scope
The implementation uses 4 relational database tables and covers 5 functional requirement groups.

**Functional Requirements**
- FR-1: Authentication and roles: register, login, logout, role-based access (`login.php`, `logout.php`, `db.php`)
- FR-2: Browse and search books (`search.php`)
- FR-3: Create a borrowing request with availability checks (`search.php`, `my_requests.php`)
- FR-4: Update request state: approve, reject, process return with late fee (`review.php`, `my_borrowing.php`)
- FR-5: Employee book management: add, edit, delete , pending-requests counter and alert (`books.php`, `header.php`)

**Non-Functional Requirements**
- NFR-1 Usability: after every operation a message is shown (green for success, red for error).
- NFR-2 Performance: queries are simple and direct, so results are displayed quickly.
- NFR-3 Security: passwords are hashed, every page checks the user role, and inputs/outputs are escaped (`mysqli_real_escape_string`, `intval`, `htmlspecialchars`).
- NFR-4 Reliability: the same book cannot be in more than one active request; the check is done in the search page before the request is saved.
- NFR-5 Employee alert: a pending-requests counter and an alert message are shown in the header.

**Business rules:** borrowing period 14 days, late fee JOD 0.15 per late day, employee staff code `LIB2026`, students cannot cancel a request.

# How to Run the Project
1. Download and install XAMPP on your computer.
2. Open the XAMPP Control Panel and start Apache and MySQL.
3. Download the project from GitHub (Code > Download ZIP) and extract the ZIP file.
4. Rename the extracted folder to `mini_library`.
5. Copy the `mini_library` folder into the XAMPP htdocs directory: C:\xampp\htdocs\
6. Open phpMyAdmin (http://localhost/phpmyadmin) and import `database/library_db.sql`. It creates the `library_db` database automatically and includes 3 sample books.
7. Open the project in your browser: http://localhost/mini_library/


# Technologies (3-Tier)
1. Tier 1 ( Presentation tier) =====> Technology ( HTML / CSS / JavaScript)
2. Tier 2 ( Business Logic ) ======>Technology (PHP)
3. Tier 3 ( Database ) =========>Technology (MySQL /library_db) 

# Database Design
- `user`: user ID, username, password hash, phone, role (Student or Employee).
- `items`: books: title, author, category, description, status (Available or Borrowed).
- `invoices`: each borrowing request: user, request / approval / due / return dates, late days, late fee, status (Pending, Approved, Rejected, Returned).
- `borrowing_details`: links a request to its books, one row per book.

One user can submit many requests, one request can contain many books, and one book can appear in many requests over time.

# Notes: Implementation vs. Stage 2 Design
- A book becomes `Borrowed` as soon as the student sends the request (reserved), to prevent two students from requesting the same book. It becomes `Available` again if the request is rejected or returned. (The Stage 1/2 documents set `Borrowed` at approval.)
- Approve, reject and return run as normal SQL updates with status checks (`AND status = 'Pending'`), not as database transactions with rollback.
- Table and field names follow the implemented database (`user`, `user_id`) instead of `Users` and `id_user` in the ERD. `borrowing_id` is not implemented. `cover_image` and `created_at` exist in `items` but are not used.
- UI-3 (My Borrowing and My Requests) is implemented as two pages: `my_borrowing.php` and `my_requests.php`.


# Project Structure
```text
mini_library/
├── database/
│   └── library_db.sql
├── tests/
│   └── test_cases.md
├── books.php
├── db.php
├── footer.php
├── header.php
├── index.php
├── login.php
├── logout.php
├── my_borrowing.php
├── my_requests.php
├── review.php
├── search.php
├── style.css
└── README.md
```