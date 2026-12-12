# Test Cases - Mini Library Book & Reference Borrowing System

**Course:** Software Engineering (901341) | **Section:** S1 | **Team:** Alpha  
**Environment:** XAMPP (Apache + MySQL), database `library_db`, browser: Chrome

---

## TC-01: Sign In & Roles (FR-1)

**Steps:**
1. Register a student account with valid data.
2. Register an employee account using the staff code `LIB2026`.
3. Log in as the student with valid data: the student pages open.
4. Log out.
5. Log in with a wrong password.
6. Log in with valid employee data.
7. The employee is redirected to the requests page.
8. Log in as a student and open `review.php` directly from the address bar.

**Expected Result:** Role-based redirect after login; "Invalid ID or password" on wrong data; unauthorized access to employee pages is blocked.  
**Actual Result:** Accounts were registered successfully. Valid login opened the role-specific pages. Wrong password showed "Invalid ID or password". The student was blocked from `review.php` and redirected to the student page.  
**Status:** Pass

---

## TC-02: Browse & Search (FR-2)

**Steps:**
1. Log in as a student and open Browse & Search.
2. Search by title: `Clean`.
3. Search by author: `Silberschatz`.
4. Search for a keyword with no match: `XYZxyz`.

**Expected Result:** Only matching books are shown; "No books found" appears when nothing matches.  
**Actual Result:** Title and author searches returned only the matching books. The no-match search showed "No books found".  
**Status:** Pass

---

## TC-03: Create Borrowing Request (FR-3)

**Steps:**
1. Log in as a student and open Browse & Search.
2. Select an available book (Clean Code) and click "Request selected books".
3. Open My Requests: the request appears with status Pending.
4. Click "Request selected books" without selecting any book: an error message appears.
5. Log in as a different student: the requested book is disabled (Borrowed).

**Expected Result:** The request is saved as Pending and shown in My Requests; borrowed books cannot be selected; an error appears when nothing is selected.  
**Actual Result:** The request was saved with status Pending and displayed in My Requests. The requested book was disabled for the other student. An error message appeared when nothing was selected.  
**Status:** Pass

---

## TC-04: Update Request State and Returns (FR-4)

**Steps:**
1. Log in as an employee and open the Requests page.
2. Reject request #1.
3. Approve request #2: the due date is set to 14 days after approval.
4. Check that the book of the rejected request is Available again.
5. Process the return of request #2 on time: late fee = 0 and the book becomes Available.
6. Late return test: change the due date of request #3 to 5 days before today in phpMyAdmin, then click Process Return: late fee = 5 x 0.15 = JOD 0.75.

**Expected Result:** Status is updated; due date = approval date + 14 days; 5 days late = JOD 0.75; the book is Available after return.  
**Actual Result:** Requests were approved and rejected successfully. The due date was set to 14 days after approval. The on-time return had no fee. The late return resulted in a JOD 0.75 fee. The book became Available after return.  
**Note:** The late return was simulated by modifying the due date in the database.  
**Status:** Pass

---

## TC-05: Employee Book Management (FR-5)

**Steps:**
1. Log in as an employee, open Books, and add a new book.
2. Check that the new book appears in the list.
3. Edit the book data.
4. Check that the changes are saved.
5. Click Delete on the book and confirm the deletion.
6. The book is removed from the list.
7. Check a Borrowed book: the Delete button is disabled.
8. Log in as a student and open `books.php`: access is blocked.

**Expected Result:** Changes persist; a Borrowed book cannot be deleted; students are blocked from the employee books page.  
**Actual Result:** Books were added, edited, and deleted after confirmation. The Delete button was disabled for the Borrowed book. The student was prevented from accessing the employee books page.  
**Status:** Pass

---

## Summary

| Test ID | Function | Status |
|---------|----------|--------|
| TC-01 | FR-1 Sign In & Roles | Pass |
| TC-02 | FR-2 Browse & Search | Pass |
| TC-03 | FR-3 Create Request | Pass |
| TC-04 | FR-4 Update (approve, reject, return) | Pass |
| TC-05 | FR-5 Admin (book management) | Pass |
