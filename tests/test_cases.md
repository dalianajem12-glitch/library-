# Test Cases - Mini Library Book & Reference Borrowing System

**Course:** Software Engineering (901341)  
**Section:** S1 | **Team:** Alpha  
**Environment:** XAMPP (Apache + MySQL), database `library_db`, browser: Chrome  
**Screenshots:** Stored in `tests/screenshots/`. Each screenshot filename identifies its test case and evidence number.

---

## TC-01: Sign In & Roles (FR-1)

**Steps:**
1. Register a student account with valid data. See [TC-01-1.png](screenshots/TC-01-1.png).
2. Register an employee account using the staff code `LIB2026`. See [TC-01-2.png](screenshots/TC-01-2.png).
3. Log in as the student with valid data: the student pages open.
4. Log out.
5. Log in with a wrong password. See [TC-01-5.png](screenshots/TC-01-5.png).
6. Log in with valid employee data. See [TC-01-7.png](screenshots/TC-01-7.png).
7. Verify that the employee is redirected to the requests page.
8. Log in as a student and open `review.php` directly from the address bar. See [TC-01-8.png](screenshots/TC-01-8.png).

**Expected Result:** Role-based redirect after login; "Invalid ID or password" on wrong data; unauthorized access to employee pages is blocked and redirected.  
**Actual Result:** Student and employee accounts were registered successfully. Valid credentials redirected each user to the appropriate role-specific page. Wrong login information displayed "Invalid ID or password". When a student attempted to open `review.php`, the system redirected the student to the search page, preventing unauthorized access.  
**Status:** Pass

---

## TC-02: Browse & Search (FR-2)

**Steps:**
1. Log in as a student and open Browse & Search.
2. Search by title: `Clean`. See [TC-02-2.png](screenshots/TC-02-2.png).
3. Search by author: `Silberschatz`. See [TC-02-3.png](screenshots/TC-02-3.png).
4. Search for a keyword with no match: `XYZxyz`. See [TC-02-4.png](screenshots/TC-02-4.png).

**Expected Result:** Only matching books are shown; "No books found" appears when nothing matches.  
**Actual Result:** Searching by title (`Clean`) and author (`Silberschatz`) filtered the list to matching books only. Searching with an unmatched keyword displayed "No books found".  
**Status:** Pass

---

## TC-03: Create Borrowing Request (FR-3)

**Steps:**
1. Log in as a student and open Browse & Search.
2. Select an available book (Clean Code) and click "Request selected books". See [TC-03-2.png](screenshots/TC-03-2.png).
3. Open My Requests and verify that the request appears with status Pending. See [TC-03-3.png](screenshots/TC-03-3.png).
4. Log in as a different student and verify that the requested book is disabled (Borrowed). See [TC-03-5.png](screenshots/TC-03-5.png).
5. Click "Request selected books" without selecting any book and verify the error message. See [TC-03-6.png](screenshots/TC-03-6.png).

**Expected Result:** The request is saved as Pending and shown in My Requests; borrowed books cannot be selected; an error appears when nothing is selected.  
**Actual Result:** The request was saved with status Pending and displayed in My Requests. The requested book was disabled for the other student. Submitting with nothing checked displayed an error message.  
**Status:** Pass

---

## TC-04: Update Request State and Returns (FR-4)

**Steps:**
1. Log in as an employee and open the Requests page.
2. Reject request #1. See [TC-04-2.png](screenshots/TC-04-2.png).
3. Approve request #2 and verify that the due date is set to 14 days after approval. See [TC-04-3.png](screenshots/TC-04-3.png).
4. Process the return of request #2 on time: late fee = 0 and the book becomes Available. See [TC-04-5.png](screenshots/TC-04-5.png).
5. Late return test: change the due date of request #3 to 5 days before today in phpMyAdmin, then click Process Return. See [TC-04-6.png](screenshots/TC-04-6.png).

**Expected Result:** Status is updated; due date = approval date + 14 days; 5 days late = JOD 0.75; the book is Available after return.  
**Actual Result:** Approving and rejecting requests updated their statuses. The due date was set to 14 days after approval. The on-time return had no fee. The late return resulted in a JOD 0.75 fee (5 × 0.15), and the book status returned to Available.  
**Note:** The late return was simulated by modifying the due date in the database.  
**Status:** Pass

---

## TC-05: Employee Book Management (FR-5)

**Steps:**
1. Log in as an employee, open Books, and add a new book. See [TC-05-1.png](screenshots/TC-05-1.png).
2. Check that the new book appears in the list.
3. Edit the book data. See [TC-05-3.png](screenshots/TC-05-3.png).
4. Log in as a student and open `books.php` directly from the address bar. See [TC-05-5.png](screenshots/TC-05-5.png).
5. Delete a book and confirm the deletion. See [TC-05-6.png](screenshots/TC-05-6.png) and [TC-05-7.png](screenshots/TC-05-7.png).
6. Check a Borrowed book and verify that the Delete button is disabled. See [TC-05-8.png](screenshots/TC-05-8.png).

**Expected Result:** Book changes persist; a Borrowed book cannot be deleted; students cannot access the employee books page.  
**Actual Result:** Adding, editing, and deleting books persisted after confirmation. Delete was disabled for Borrowed books. Students attempting to open `books.php` were redirected to the search page, preventing unauthorized access.  
**Status:** Pass

---

## Summary

| Test ID | Function | Status |
|---------|----------|--------|
| TC-01 | FR-1 Sign In & Roles | Pass |
| TC-02 | FR-2 Browse & Search | Pass |
| TC-03 | FR-3 Create Request | Pass |
| TC-04 | FR-4 Update / Approve / Return | Pass |
| TC-05 | FR-5 Book Management (CRUD) | Pass |
