# Database Management Systems (ETCCMS304): Solved Question Bank

> Answers written to match marking scheme: **2 marks = 2-4 crisp points**, **10 marks = structured parts**.
> SQL/PL-SQL is written in **Oracle syntax**. Diagrams are text sketches, redraw with boxes (entities), diamonds (relationships), ovals (attributes) in the exam.

---

# UNIT 1

## Section A (2 Marks Each)

### Q1. File System vs DBMS

| Basis | File System | DBMS |
|---|---|---|
| Redundancy | High, same data repeated in many files | Minimal, controlled by normalization |
| Data access | Program-dependent, no query language | SQL gives easy, flexible queries |
| Security and concurrency | Weak, no multi-user control | Strong, access control and locking |
| Recovery | Manual backup | Automatic backup and recovery |

### Q2. Four characteristics of a DBMS
1. Reduced data redundancy and inconsistency.
2. Data independence (storage changes don't affect applications).
3. Concurrent multi-user access with transaction support (ACID).
4. Data security and integrity enforced through constraints and authorization.

### Q3. Banking: file system vs DBMS

| Aspect | File System | DBMS |
|---|---|---|
| Storage | Separate files (accounts.txt, customers.txt), customer address repeated in each | Related tables (CUSTOMER, ACCOUNT) linked by keys, no repetition |
| Retrieval | Custom program scans file sequentially | One SQL query, e.g. `SELECT * FROM ACCOUNT WHERE CustID=10` (uses indexes) |
| Consistency | Update one file, forget the other, data mismatches | Constraints and transactions keep it consistent |

### Q4. Online shopping keys
- **Primary keys:** CustomerID (CUSTOMER), OrderID (ORDERS), ProductID (PRODUCT), (OrderID, ProductID) in ORDER_ITEM.
- **Foreign keys:** ORDERS.CustomerID → CUSTOMER, ORDER_ITEM.OrderID → ORDERS, ORDER_ITEM.ProductID → PRODUCT.
- **Candidate keys:** CustomerID, Email and Phone in CUSTOMER (each uniquely identifies a customer). CustomerID is chosen as primary.

### Q5. Hospital integrity constraints
1. **Entity integrity:** PatientID, DoctorID, AppointmentID are PKs, never NULL or duplicate.
2. **Referential integrity:** APPOINTMENT.PatientID and DoctorID must exist in PATIENT and DOCTOR.
3. **Domain integrity:** Age > 0, Gender in ('M','F','O'), valid date/time formats.
4. **Unique/business constraint:** a doctor can't have two appointments at the same date and time, `UNIQUE(DoctorID, AppDate, AppTime)`.

### Q6. Specialization vs Generalization (Employee system)

| Specialization | Generalization |
|---|---|
| Top-down: one entity split into sub-entities | Bottom-up: several entities combined into one |
| EMPLOYEE → MANAGER, ENGINEER, CLERK (each with extra attributes) | MANAGER, ENGINEER, CLERK share name, ID, salary, so merge into EMPLOYEE |

### Q7. When snowflake is preferable
1. Dimension tables are large with deep hierarchies (Product → Subcategory → Category), normalizing saves storage.
2. Dimension attributes change often, updating one normalized table avoids anomalies.
3. A sub-dimension is shared by many dimensions (e.g. Geography used by both Customer and Store).

### Q8. Transitive dependency
EmployeeID → DepartmentID and DepartmentID → DepartmentName.
So **EmployeeID → DepartmentName is a transitive dependency** (non-key attribute depends on the key through another non-key attribute).
Fix: EMPLOYEE(EmployeeID, EmployeeName, DepartmentID) and DEPARTMENT(DepartmentID, DepartmentName).

### Q9. Is STUDENT in 2NF?
Key = (StudentID, CourseID).
- StudentID → StudentName: partial dependency.
- CourseID → CourseName: partial dependency.

So it is **NOT in 2NF**. After decomposition:
STUDENT(StudentID, StudentName), COURSE(CourseID, CourseName), RESULT(StudentID, CourseID, Grade).

### Q10. Star schema
- **Fact table:** SALES_FACT(TimeKey, ProductKey, CustomerKey, StoreKey, Quantity, Amount). Holds numeric measures and FKs.
- **Dimension tables:** DIM_TIME, DIM_PRODUCT, DIM_CUSTOMER, DIM_STORE.

| Star | Snowflake |
|---|---|
| Denormalized dimensions | Normalized dimensions split into sub-tables |
| Fewer joins, faster queries | More joins, slower queries |
| More redundancy, more storage | Less redundancy, less storage |
| Simple design | Complex design |

## Section B (10 Marks Each)

### Q11. Hospital Management System

**Entities:** PATIENT(PatientID, Name, Age, Gender, Phone, Address), DOCTOR(DoctorID, Name, Specialization, Phone), APPOINTMENT(AppID, AppDate, AppTime, Status), DEPARTMENT(DeptID, DeptName, Location).

**a) ER diagram with cardinalities**
```
 DEPARTMENT ──(1)──< Works_In >──(N)── DOCTOR ──(1)──< Attends >──(N)── APPOINTMENT ──(N)──< Books >──(1)── PATIENT
```
- Department : Doctor = 1:N
- Doctor : Appointment = 1:N
- Patient : Appointment = 1:N
- Patient : Doctor = M:N (resolved through APPOINTMENT)

**b) Relational schema**
```
DEPARTMENT(DeptID PK, DeptName, Location)
DOCTOR(DoctorID PK, Name, Specialization, Phone, DeptID FK→DEPARTMENT)
PATIENT(PatientID PK, Name, Age, Gender, Phone, Address)
APPOINTMENT(AppID PK, AppDate, AppTime, Status,
            PatientID FK→PATIENT, DoctorID FK→DOCTOR)
```

### Q12. University Database

**a) Entities, attributes, relationships**
- STUDENT(StudentID, Name, Email, DOB)
- COURSE(CourseID, Title, Credits)
- FACULTY(FacultyID, Name, Department, Email)
- ENROLLMENT(Semester, Grade), from the M:N relationship
- **Relationships:** Student–Course is M:N (enrolls), Faculty–Course is 1:N (teaches)

**b) ER diagram**
```
 STUDENT (N) ──< Enrolls >── (M) COURSE (N) ──< Teaches >── (1) FACULTY
                  (Semester, Grade)
```

**c) Keys**

| Table | PK | FK |
|---|---|---|
| STUDENT | StudentID | none |
| FACULTY | FacultyID | none |
| COURSE | CourseID | FacultyID → FACULTY |
| ENROLLMENT | (StudentID, CourseID, Semester) | StudentID → STUDENT, CourseID → COURSE |

### Q13. STUDENT_COURSE

**a) Candidate keys**
Closure of (StudentID, CourseID):
- StudentID → StudentName
- CourseID → CourseName, FacultyID, then FacultyID → FacultyName
- (StudentID, CourseID) → Semester

(StudentID, CourseID)⁺ = {StudentID, StudentName, CourseID, CourseName, FacultyID, FacultyName, Semester} = all attributes.
StudentID⁺ and CourseID⁺ alone don't cover everything. So the **only candidate key is (StudentID, CourseID)**.

**b) Candidate key vs Primary key**

| Candidate Key | Primary Key |
|---|---|
| Any minimal set of attributes that uniquely identifies a tuple | The one candidate key chosen to identify tuples |
| A table can have several | Only one per table |
| Non-chosen ones may allow NULL | Cannot be NULL |

**c) Justification**
1. **Uniqueness:** its closure covers every attribute.
2. **Minimality:** removing either attribute leaves a closure missing attributes, so no proper subset is a key.

### Q14. EMPLOYEE normalization

**Key:** (EmpID, ProjectID). EmpID gives EmpName, DeptID, DeptName, ManagerName; ProjectID gives ProjectName. Together they cover all.

**a) Dependencies**
- **Partial:** EmpID → EmpName, DeptID and ProjectID → ProjectName (depend on part of the key).
- **Transitive:** EmpID → DeptID → DeptName, ManagerName.

**b) Normalization**
- **1NF:** all attributes atomic, already in 1NF.
- **2NF (remove partial):** R1(EmpID, EmpName, DeptID, DeptName, ManagerName), R2(ProjectID, ProjectName), R3(EmpID, ProjectID).
- **3NF (remove transitive from R1):** EMPLOYEE(EmpID, EmpName, DeptID), DEPARTMENT(DeptID, DeptName, ManagerName).

**c) Final schemas**
```
EMPLOYEE(EmpID PK, EmpName, DeptID FK)
DEPARTMENT(DeptID PK, DeptName, ManagerName)
PROJECT(ProjectID PK, ProjectName)
EMP_PROJECT(EmpID FK, ProjectID FK)   PK = (EmpID, ProjectID)
```

### Q15. Library Management System

**a) ER diagram**
```
 PUBLISHER (1) ──< Publishes >── (N) BOOK (M) ──< Written_By >── (N) AUTHOR
                                      │ (M)
                                  < Issued_To >  (IssueDate, DueDate, ReturnDate, Fine)
                                      │ (N)
                                   MEMBER
```
- Publisher : Book = 1:N
- Book : Author = M:N
- Book : Member = M:N via issue

**b) Keys**
- **PKs:** BookID, AuthorID, PublisherID, MemberID, IssueID.
- **FKs:** BOOK.PublisherID, BOOK_AUTHOR(BookID, AuthorID), BOOK_ISSUE(BookID, MemberID).
- **Candidate keys:** ISBN (BOOK), Email (MEMBER).

**c) Relational tables**
```
PUBLISHER(PublisherID PK, Name, Address)
AUTHOR(AuthorID PK, Name, Country)
BOOK(BookID PK, Title, ISBN, Edition, Price, PublisherID FK)
BOOK_AUTHOR(BookID FK, AuthorID FK)            PK=(BookID, AuthorID)
MEMBER(MemberID PK, Name, Email, Phone, JoinDate)
BOOK_ISSUE(IssueID PK, BookID FK, MemberID FK, IssueDate, DueDate, ReturnDate, Fine)
```

**d) Integrity constraints**
- Entity: PKs NOT NULL and unique.
- Referential: every FK matches an existing PK.
- Domain: Price > 0, ReturnDate ≥ IssueDate.
- Unique: ISBN and Email are UNIQUE.

### Q16. Banking Application

**a) ER model**
CUSTOMER(CustID, Name, Address, Phone), BRANCH(BranchID, Name, City), ACCOUNT(AccNo, Type, Balance, OpenDate), TRANSACTION(TxnID, Type, Amount, TxnDate).

**b) Relationships**
```
 BRANCH (1) ──< Holds >── (N) ACCOUNT (1) ──< Has >── (N) TRANSACTION     ← one-to-many
 CUSTOMER (M) ──< Owns >── (N) ACCOUNT                                    ← many-to-many (joint accounts)
```

**c) Relational schema**
```
BRANCH(BranchID PK, Name, City)
CUSTOMER(CustID PK, Name, Address, Phone)
ACCOUNT(AccNo PK, Type, Balance, OpenDate, BranchID FK)
CUSTOMER_ACCOUNT(CustID FK, AccNo FK)         PK=(CustID, AccNo)
TRANSACTION(TxnID PK, AccNo FK, Type, Amount, TxnDate)
```

**d) How an RDBMS supports banking**
1. **ACID transactions:** fund transfer is all-or-nothing.
2. **Integrity constraints:** balance can't go negative, every transaction belongs to a valid account.
3. **Concurrency control:** locking stops two users corrupting one balance.
4. **Security:** role-based access for tellers, managers, customers.
5. **Recovery:** logs and backups restore data after a crash.
6. **SQL:** fast statements, reports, audits.

### Q17. BOOK_ISSUE

**a) Candidate key:** (BookID, MemberID).
BookID → BookTitle, AuthorID → AuthorName; MemberID → MemberName; together → IssueDate, ReturnDate. Closure covers all, neither attribute alone does.

**b) Step-by-step normalization**
- **1NF:** atomic attributes, holds.
- **2NF (remove partial):** BOOK(BookID, BookTitle, AuthorID, AuthorName), MEMBER(MemberID, MemberName), ISSUE(BookID, MemberID, IssueDate, ReturnDate).
- **3NF:** in BOOK, BookID → AuthorID → AuthorName is transitive, split: BOOK(BookID, BookTitle, AuthorID), AUTHOR(AuthorID, AuthorName).

**c) Final schema**
```
AUTHOR(AuthorID PK, AuthorName)
BOOK(BookID PK, BookTitle, AuthorID FK→AUTHOR)
MEMBER(MemberID PK, MemberName)
ISSUE(BookID FK, MemberID FK, IssueDate, ReturnDate)   PK=(BookID, MemberID)
```

### Q18. Aggregation

**a) Definition:** basic ER can't show a relationship between a *relationship* and an entity. **Aggregation** treats a relationship set (with its participating entities) as one higher-level abstract entity so it can take part in another relationship.

**b) ER diagram**
```
 EMPLOYEE (M) ──< Works_On >── (N) PROJECT
          └──────────┬────────────┘        ← box drawn around this = aggregation
                     │ (N)
                < Assigned_By >
                     │ (1)
                 DEPARTMENT
```
The employee–project work relationship is aggregated, and DEPARTMENT relates to that whole unit.

**c) Relational schema**
```
EMPLOYEE(EmpID PK, EmpName, Salary)
PROJECT(ProjID PK, ProjName, Budget)
DEPARTMENT(DeptID PK, DeptName)
WORKS_ON(EmpID FK, ProjID FK, Role, Hours)           PK=(EmpID, ProjID)
ASSIGNED_BY(DeptID FK, EmpID, ProjID)                PK=(DeptID, EmpID, ProjID)
            FK (EmpID, ProjID) → WORKS_ON
```

### Q19. College Management System

**a) ER diagram**
```
 DEPARTMENT (1) ──< Offers >── (N) COURSE
 DEPARTMENT (1) ──< Employs >── (N) FACULTY (1) ──< Teaches >── (N) COURSE
 DEPARTMENT (1) ──< Admits >── (N) STUDENT
 STUDENT (M) ──< Enrolls (Semester, Grade) >── (N) COURSE
```
Attributes: STUDENT(StudentID, Name, Email, DOB), FACULTY(FacultyID, Name, Email), DEPARTMENT(DeptID, DeptName), COURSE(CourseID, Title, Credits).

**b) and c) Relational schema with keys**

| Table | Primary key | Candidate keys | Foreign keys |
|---|---|---|---|
| DEPARTMENT(DeptID, DeptName) | DeptID | DeptName | none |
| FACULTY(FacultyID, Name, Email, DeptID) | FacultyID | Email | DeptID → DEPARTMENT |
| COURSE(CourseID, Title, Credits, DeptID, FacultyID) | CourseID | CourseID | DeptID → DEPARTMENT, FacultyID → FACULTY |
| STUDENT(StudentID, Name, Email, DOB, DeptID) | StudentID | Email | DeptID → DEPARTMENT |
| ENROLLMENT(StudentID, CourseID, Semester, Grade) | (StudentID, CourseID, Semester) | same | StudentID → STUDENT, CourseID → COURSE |

**d) Normal form check**
- **1NF:** all attributes atomic.
- **2NF:** in ENROLLMENT, Grade depends on the full composite key; other tables have single-attribute PKs, so no partial dependency.
- **3NF:** no non-key attribute depends on another non-key attribute; department details live only in DEPARTMENT.
- **BCNF:** every determinant (DeptID, FacultyID, CourseID, StudentID, the composite key, Email) is a candidate key.

So the schema satisfies **3NF and BCNF**.

### Q20. Sales Data Warehouse

**a) Star schema design**
- **Fact:** SALES_FACT(TimeKey FK, ProductKey FK, CustomerKey FK, RegionKey FK, Quantity, Amount, Discount)
- **Dimensions:**
  - DIM_TIME(TimeKey, Date, Month, Quarter, Year)
  - DIM_PRODUCT(ProductKey, Name, Brand, Category, SubCategory)
  - DIM_CUSTOMER(CustomerKey, Name, Gender, AgeGroup, City)
  - DIM_REGION(RegionKey, City, State, Country)

**b) Diagram**
```
              DIM_TIME
                 │
 DIM_PRODUCT ── SALES_FACT ── DIM_CUSTOMER
                 │
             DIM_REGION
```

**c) Snowflake conversion** (normalize the dimensions)
```
SALES_FACT → DIM_PRODUCT  → DIM_SUBCATEGORY → DIM_CATEGORY
SALES_FACT → DIM_REGION   → DIM_STATE → DIM_COUNTRY
SALES_FACT → DIM_TIME     → DIM_MONTH → DIM_YEAR
SALES_FACT → DIM_CUSTOMER → DIM_CITY
```

**d) Comparison**

| Parameter | Star | Snowflake |
|---|---|---|
| Query performance | Faster (fewer joins) | Slower (more joins) |
| Storage | More (redundant dimension data) | Less (normalized) |
| Complexity | Simple, easy to understand | Complex design and queries |

---

# UNIT 2

## Section A (2 Marks Each)

### Q1. DELETE vs TRUNCATE vs DROP

| Basis | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Type | DML | DDL | DDL |
| Removes | Selected rows (WHERE) or all rows | All rows, structure stays | Whole table (data + structure) |
| Rollback | Possible | Not possible (auto-commit) | Not possible |
| Speed | Slower (row by row, logged) | Fast | Fast |

```sql
DELETE FROM student WHERE roll_no = 5;
TRUNCATE TABLE student;
DROP TABLE student;
```

### Q2. INNER JOIN and LEFT JOIN
Tables: EMPLOYEE(EmpID, EmpName, DeptID), DEPARTMENT(DeptID, DeptName)

```sql
-- INNER JOIN: only matching rows
SELECT e.EmpName, d.DeptName
FROM employee e INNER JOIN department d ON e.DeptID = d.DeptID;

-- LEFT JOIN: all employees, NULL dept if no match
SELECT e.EmpName, d.DeptName
FROM employee e LEFT JOIN department d ON e.DeptID = d.DeptID;
```
INNER JOIN drops an employee with no department. LEFT JOIN keeps them with `DeptName = NULL`.

### Q3. Impact of indexing on query performance
1. **Faster reads:** the DB uses the index (B-tree) to jump to rows instead of a full table scan, so SELECT with WHERE, JOIN, ORDER BY speeds up.
2. **Slower writes:** every INSERT/UPDATE/DELETE must also update the index.
3. **Extra storage:** indexes take disk space.
Net: good for read-heavy columns, bad if overused.

### Q4. Views improving security
1. **Column hiding:** show only non-sensitive columns (e.g. hide Salary, Aadhaar).
2. **Row restriction:** a view with WHERE shows a user only their department's rows.
3. **No direct table access:** users get privileges on the view, not the base table.
4. **Hides complexity and structure:** joins and table names stay hidden.

### Q5. UNION vs UNION ALL

| UNION | UNION ALL |
|---|---|
| Combines results, **removes duplicates** | Combines results, **keeps duplicates** |
| Slower (needs sort/distinct) | Faster |

Both need the same number of columns with compatible data types.

### Q6. Window functions to rank employees by salary
- `RANK()`: ties get the same rank, gaps follow (1,2,2,4).
- `DENSE_RANK()`: ties same rank, no gaps (1,2,2,3).
- `ROW_NUMBER()`: unique sequence, ties broken arbitrarily (1,2,3,4).

```sql
SELECT EmpName, Salary, RANK() OVER (ORDER BY Salary DESC) AS rnk FROM employee;
```

### Q7. Clustered vs Non-clustered index

| Clustered | Non-clustered |
|---|---|
| Table rows are **physically sorted** by the key | Separate structure holding key + pointer to the row |
| Only **one** per table | Many per table |
| Faster for range queries | Extra lookup step to fetch the row |
| Usually created on the primary key | Created on frequently searched columns |

### Q8. Clauses for monthly sales report
- `SELECT` with aggregate (`SUM`, `COUNT`)
- `FROM` (and `JOIN` if needed)
- `WHERE` (optional date filter)
- `GROUP BY` month
- `HAVING` (optional filter on groups)
- `ORDER BY` month

```sql
SELECT TO_CHAR(sale_date,'YYYY-MM') AS month, SUM(amount) AS total_sales
FROM sales
GROUP BY TO_CHAR(sale_date,'YYYY-MM')
ORDER BY month;
```

### Q9. Subquery example
A subquery is a query nested inside another query.
```sql
-- Employees earning more than the average salary
SELECT EmpName, Salary
FROM employee
WHERE Salary > (SELECT AVG(Salary) FROM employee);
```
The inner query runs first and returns the average; the outer query uses it.

### Q10. Window functions with two examples
A window function does a calculation across a set of related rows **without collapsing them** (unlike GROUP BY). Syntax: `function() OVER (PARTITION BY ... ORDER BY ...)`.

```sql
-- Example 1: rank within each department
SELECT EmpName, DeptID, Salary,
       RANK() OVER (PARTITION BY DeptID ORDER BY Salary DESC) AS dept_rank
FROM employee;

-- Example 2: department average shown next to every employee
SELECT EmpName, DeptID, Salary,
       AVG(Salary) OVER (PARTITION BY DeptID) AS dept_avg
FROM employee;
```

## Section B (10 Marks Each)

### Q11. CUSTOMER and ORDERS

**a) Create tables**
```sql
CREATE TABLE customer (
  CustomerID   NUMBER PRIMARY KEY,
  CustomerName VARCHAR2(50) NOT NULL,
  City         VARCHAR2(30)
);

CREATE TABLE orders (
  OrderID    NUMBER PRIMARY KEY,
  CustomerID NUMBER REFERENCES customer(CustomerID),
  OrderDate  DATE,
  Amount     NUMBER(10,2)
);
```

**b) Insert records**
```sql
INSERT INTO customer VALUES (1, 'Rahul Sharma', 'Delhi');
INSERT INTO customer VALUES (2, 'Priya Singh',  'Mumbai');
INSERT INTO customer VALUES (3, 'Amit Verma',   'Delhi');
INSERT INTO customer VALUES (4, 'Neha Gupta',   'Pune');
INSERT INTO customer VALUES (5, 'Karan Mehta',  'Chennai');

INSERT INTO orders VALUES (101, 1, TO_DATE('2026-01-10','YYYY-MM-DD'), 12000);
INSERT INTO orders VALUES (102, 2, TO_DATE('2026-01-15','YYYY-MM-DD'), 8000);
INSERT INTO orders VALUES (103, 3, TO_DATE('2026-02-01','YYYY-MM-DD'), 25000);
INSERT INTO orders VALUES (104, 1, TO_DATE('2026-02-12','YYYY-MM-DD'), 5000);
INSERT INTO orders VALUES (105, 4, TO_DATE('2026-03-05','YYYY-MM-DD'), 15000);
COMMIT;
```

**c) Customers from Delhi**
```sql
SELECT * FROM customer WHERE City = 'Delhi';
```

**d) Orders with amount > ₹10,000**
```sql
SELECT * FROM orders WHERE Amount > 10000;
```

**e) Update a customer's city**
```sql
UPDATE customer SET City = 'Gurugram' WHERE CustomerID = 5;
COMMIT;
```

### Q12. EMPLOYEE and DEPARTMENT

**a) INNER JOIN**
```sql
SELECT e.EmpName, d.DeptName
FROM employee e
INNER JOIN department d ON e.DeptID = d.DeptID;
```

**b) LEFT JOIN (all departments, even without employees)**
Departments must be the left table.
```sql
SELECT d.DeptName, e.EmpName
FROM department d
LEFT JOIN employee e ON d.DeptID = e.DeptID;
```

**c) INNER vs OUTER JOIN with outputs**
Sample data: EMPLOYEE = (1, Ravi, 10), (2, Sita, 20), (3, Arun, NULL). DEPARTMENT = (10, HR), (20, IT), (30, Sales).

| Join | Output (EmpName, DeptName) |
|---|---|
| INNER | (Ravi, HR), (Sita, IT) |
| LEFT OUTER (employee left) | (Ravi, HR), (Sita, IT), (Arun, NULL) |
| RIGHT OUTER | (Ravi, HR), (Sita, IT), (NULL, Sales) |
| FULL OUTER | all of the above rows combined |

- **INNER JOIN:** only matching rows.
- **OUTER JOIN:** matching rows plus unmatched rows from one or both sides (NULL filled).

### Q13. CUSTOMER ----< ORDERS >---- PRODUCT

**a) Relationship diagram**
```
 CUSTOMER (1) ────< places >──── (N) ORDERS (N) ────< contains >──── (1) PRODUCT
 CustomerID PK                      OrderID PK                         ProductID PK
                                    CustomerID FK, ProductID FK, OrderDate
```
ORDERS sits in the middle: it resolves the many-to-many between CUSTOMER and PRODUCT.

**b) JOIN query**
```sql
SELECT c.CustomerName, p.ProductName, o.OrderDate
FROM orders o
JOIN customer c ON o.CustomerID = c.CustomerID
JOIN product  p ON o.ProductID  = p.ProductID;
```

**c) How JOINs execute internally**
The optimizer picks one of three algorithms:
1. **Nested Loop Join:** for each row of the outer table, scan/probe the inner table (index) for matches. Good for small tables or indexed joins.
2. **Hash Join:** build a hash table on the smaller table's join key, then probe it with rows of the larger table. Good for large unsorted equi-joins.
3. **Sort-Merge Join:** sort both tables on the join key, then merge. Good when data is already sorted or for range joins.

### Q14. STUDENT(StudentID, Name, CGPA)

**a) CGPA above average**
```sql
SELECT * FROM student
WHERE CGPA > (SELECT AVG(CGPA) FROM student);
```

**b) Highest CGPA**
```sql
SELECT * FROM student
WHERE CGPA = (SELECT MAX(CGPA) FROM student);
```

**c) Correlated vs non-correlated**

| Non-correlated | Correlated |
|---|---|
| Inner query is independent, runs **once** | Inner query refers to the outer query's row, runs **once per outer row** |
| Faster | Slower |

```sql
-- Non-correlated
SELECT * FROM student WHERE CGPA > (SELECT AVG(CGPA) FROM student);

-- Correlated: students with CGPA above the average of their own department
SELECT s.Name FROM student s
WHERE s.CGPA > (SELECT AVG(CGPA) FROM student WHERE DeptID = s.DeptID);
```
(The correlated example assumes a DeptID column.)

### Q15. UG_STUDENTS and PG_STUDENTS
Assume both have (StudentID, Name).

```sql
-- a) UNION: all distinct rows from both
SELECT StudentID, Name FROM ug_students
UNION
SELECT StudentID, Name FROM pg_students;

-- b) UNION ALL: all rows, duplicates kept
SELECT StudentID, Name FROM ug_students
UNION ALL
SELECT StudentID, Name FROM pg_students;

-- c) INTERSECT: rows present in both
SELECT StudentID, Name FROM ug_students
INTERSECT
SELECT StudentID, Name FROM pg_students;

-- d) MINUS (Oracle) / EXCEPT (standard SQL, PostgreSQL, SQL Server): in UG but not PG
SELECT StudentID, Name FROM ug_students
MINUS
SELECT StudentID, Name FROM pg_students;
```

**Analysis**

| Operation | Result | Duplicates |
|---|---|---|
| UNION | A ∪ B | removed |
| UNION ALL | A + B | kept |
| INTERSECT | A ∩ B | removed |
| MINUS / EXCEPT | A − B (order matters) | removed |

### Q16. E-Commerce: view and index

**a) View** (assuming ORDERS(OrderID, CustomerID, Amount) and CUSTOMER(CustomerID, CustomerName))
```sql
CREATE OR REPLACE VIEW HIGH_VALUE_CUSTOMERS AS
SELECT c.CustomerID, c.CustomerName, SUM(o.Amount) AS total_purchase
FROM customer c
JOIN orders o ON c.CustomerID = o.CustomerID
GROUP BY c.CustomerID, c.CustomerName
HAVING SUM(o.Amount) > 50000;
```

**b) Index on CustomerID**
```sql
CREATE INDEX idx_orders_custid ON orders(CustomerID);
```

**c) Clustered vs non-clustered**

| Clustered | Non-clustered |
|---|---|
| Data rows stored in key order | Separate index with pointers to rows |
| One per table | Many per table |
| Fast range scans | Needs extra lookup |

**d) When indexing degrades performance**
1. Tables with **heavy INSERT/UPDATE/DELETE**, since every index must be maintained.
2. **Small tables**, where a full scan is already cheap.
3. **Low-cardinality columns** (e.g. Gender), index gives little benefit.
4. **Too many indexes**, which waste storage and slow writes.
5. Queries that fetch a **large percentage of rows**, where a full scan beats index lookups.

### Q17. Retail sales analysis
Assumed schema: CUSTOMER(CustomerID, CustomerName), ORDERS(OrderID, CustomerID, OrderDate), PRODUCTS(ProductID, ProductName, Category), SALES(SaleID, OrderID, ProductID, Quantity, SaleAmount).

**a) Top 5 customers by sales value**
```sql
SELECT c.CustomerName, SUM(s.SaleAmount) AS total_sales
FROM customer c
JOIN orders o ON c.CustomerID = o.CustomerID
JOIN sales  s ON o.OrderID = s.OrderID
GROUP BY c.CustomerName
ORDER BY total_sales DESC
FETCH FIRST 5 ROWS ONLY;
```

**b) Best-selling products**
```sql
SELECT p.ProductName, SUM(s.Quantity) AS units_sold
FROM products p
JOIN sales s ON p.ProductID = s.ProductID
GROUP BY p.ProductName
ORDER BY units_sold DESC
FETCH FIRST 5 ROWS ONLY;
```

**c) Category-wise sales report**
```sql
SELECT p.Category, SUM(s.SaleAmount) AS category_sales
FROM products p
JOIN sales s ON p.ProductID = s.ProductID
GROUP BY p.Category
ORDER BY category_sales DESC;
```

**d) How reports support business intelligence**
1. Top customers: target loyalty offers and retention.
2. Best sellers: improve stock planning and avoid stock-outs.
3. Category sales: decide where to invest, promote or discontinue.
4. Trends over time help forecasting and data-driven decisions.

### Q18. Window functions on EMPLOYEE(EmpID, EmpName, Department, Salary)

```sql
-- a) RANK(): ties share rank, gaps follow
SELECT EmpName, Department, Salary,
       RANK() OVER (ORDER BY Salary DESC) AS rank_no
FROM employee;

-- b) DENSE_RANK(): ties share rank, no gaps
SELECT EmpName, Department, Salary,
       DENSE_RANK() OVER (ORDER BY Salary DESC) AS dense_rank_no
FROM employee;

-- c) ROW_NUMBER(): unique sequence
SELECT EmpName, Department, Salary,
       ROW_NUMBER() OVER (ORDER BY Salary DESC) AS row_no
FROM employee;

-- d) Department-wise average salary using window function
SELECT EmpName, Department, Salary,
       AVG(Salary) OVER (PARTITION BY Department) AS dept_avg_salary
FROM employee;
```

**Tie example** (salaries 90k, 80k, 80k, 70k):

| Salary | RANK | DENSE_RANK | ROW_NUMBER |
|---|---|---|---|
| 90k | 1 | 1 | 1 |
| 80k | 2 | 2 | 2 |
| 80k | 2 | 2 | 3 |
| 70k | 4 | 3 | 4 |

### Q19. E-Commerce Analytics (Case Study)
Assumed schema: CUSTOMER(CustomerID, Name), ORDERS(OrderID, CustomerID, OrderDate), PRODUCTS(ProductID, ProductName, Price), ORDER_ITEMS(OrderID, ProductID, Quantity), PAYMENTS(PaymentID, OrderID, Amount, PaymentDate, Status).

**a) Queries**
```sql
-- Monthly revenue
SELECT TO_CHAR(PaymentDate,'YYYY-MM') AS month, SUM(Amount) AS revenue
FROM payments
WHERE Status = 'SUCCESS'
GROUP BY TO_CHAR(PaymentDate,'YYYY-MM')
ORDER BY month;

-- Top customers
SELECT c.Name, SUM(p.Amount) AS total_spent
FROM customer c
JOIN orders o   ON c.CustomerID = o.CustomerID
JOIN payments p ON o.OrderID = p.OrderID
GROUP BY c.Name
ORDER BY total_spent DESC
FETCH FIRST 10 ROWS ONLY;

-- Product-wise sales
SELECT pr.ProductName, SUM(oi.Quantity) AS units, SUM(oi.Quantity * pr.Price) AS revenue
FROM products pr
JOIN order_items oi ON pr.ProductID = oi.ProductID
GROUP BY pr.ProductName
ORDER BY revenue DESC;

-- Repeat customers (more than one order)
SELECT c.Name, COUNT(o.OrderID) AS order_count
FROM customer c
JOIN orders o ON c.CustomerID = o.CustomerID
GROUP BY c.Name
HAVING COUNT(o.OrderID) > 1;
```

**b) SQL concepts used**
- **JOINs:** combine customers, orders, payments, products.
- **GROUP BY + aggregate functions:** SUM, COUNT.
- **HAVING:** filter groups (repeat customers).
- **WHERE:** filter successful payments.
- **ORDER BY + FETCH FIRST:** top-N results.
- **Date functions:** TO_CHAR for monthly grouping.
- **Subqueries** can also be used (e.g. customers above average spend).

**c) How SQL supports e-commerce decisions**
1. Monthly revenue shows seasonality, helping plan sales and inventory.
2. Top customers: loyalty programs and personalized offers.
3. Product-wise sales: stock, pricing and discount decisions.
4. Repeat customers measure retention and campaign success.
5. Quick, accurate reports replace guesswork.

### Q20. Banking database with 10 million transactions

**a) Why queries become slow**
1. **Full table scans:** no index on search columns, so all 10M rows are read.
2. **Large joins and sorts** over huge data.
3. **SELECT \*** fetches unneeded columns.
4. **Heavy concurrent load**, locking and I/O contention.
5. **Outdated statistics** lead to bad execution plans.

**b) Suitable indexes**
```sql
CREATE INDEX idx_txn_acc      ON transactions(AccountNo);
CREATE INDEX idx_txn_date     ON transactions(TxnDate);
CREATE INDEX idx_txn_acc_date ON transactions(AccountNo, TxnDate);  -- composite
```
Primary key on TxnID (automatic index).

**c) With vs without index**
Query: `SELECT * FROM transactions WHERE AccountNo = 5001;`

| Aspect | Without index | With index |
|---|---|---|
| Method | Full table scan, reads all 10M rows | Index range/unique scan, reads a few blocks |
| Complexity | O(n) | O(log n) |
| Time | Seconds to minutes | Milliseconds |
| I/O | Very high | Very low |

**d) B-Tree index diagram**
```
                    [ 50 | 100 ]                      ← root
                   /      |      \
          [20|35]      [60|80]     [120|150]          ← internal nodes
          /  |  \       /  |  \       /  |  \
        [..][..][..]  [..][..][..]  [..][..][..]      ← leaf nodes (key + row pointer)
         ←→  ←→  ←→  ←→  ←→  ←→  ←→  ←→  ←→          ← leaves linked for range scans
```
- Balanced tree: every leaf at the same depth, so search time is O(log n).
- Leaf nodes hold keys with ROWIDs (pointers to rows) and are linked, which makes range queries fast.
- To find 80: root → middle branch → find 80 in leaf → follow pointer to row.

---

# UNIT 3

## Section A (2 Marks Each)

*(The paper lists Q1 twice, so they are answered as Q1(a) and Q1(b).)*

### Q1(a). Transaction with an example
A **transaction** is a logical unit of work made of one or more operations that execute as a whole: either all succeed (COMMIT) or none do (ROLLBACK).

Example: transferring ₹1000 from account A to B.
```sql
UPDATE account SET balance = balance - 1000 WHERE acc_no = 'A';
UPDATE account SET balance = balance + 1000 WHERE acc_no = 'B';
COMMIT;
```
If anything fails midway, ROLLBACK undoes the debit.

### Q1(b). Optimistic vs Pessimistic locking (online ticket booking)

| Optimistic | Pessimistic |
|---|---|
| Assumes conflicts are rare, **no lock** while working | Assumes conflicts are likely, **locks the seat row first** |
| At commit, checks if data changed (version number/timestamp). If changed, the booking fails and retries | Others wait until the lock is released |
| High concurrency, good for browsing/low contention | Safer for the final payment/confirm step, but can cause waiting |

### Q2. COMMIT vs SAVEPOINT

| COMMIT | SAVEPOINT |
|---|---|
| Makes all changes **permanent** and ends the transaction | Marks a **point inside** a transaction |
| Cannot be rolled back after | Lets you `ROLLBACK TO savepoint_name` and undo only part of the work |

```sql
SAVEPOINT sp1;
-- more statements
ROLLBACK TO sp1;   -- undo back to sp1 only
COMMIT;            -- make the rest permanent
```

### Q3. Consequences of violating consistency
1. Invalid or corrupt data (e.g. negative balance, orphan records).
2. Wrong reports and business decisions.
3. Loss of trust, financial loss, and legal/audit problems.
4. Broken integrity constraints (PK/FK rules), causing application errors.

### Q4. Security mechanisms for a hospital database
1. **Authentication:** unique usernames/passwords, multi-factor login.
2. **Authorization / RBAC:** doctors see medical records, receptionists see only appointments.
3. **Encryption:** patient data encrypted at rest and in transit.
4. **Auditing and logging:** track who accessed which record.
5. **Backups and views:** regular backups, views to hide sensitive columns.

### Q5. Functions vs Procedures

| Function | Procedure |
|---|---|
| **Must return** a value | May or may not return a value (can use OUT parameters) |
| Can be called inside SQL (`SELECT func(x) FROM ...`) | Called with `EXEC` or from a PL/SQL block, not inside SELECT |
| Used for calculations | Used for actions (insert, update, business logic) |

### Q6. Concurrency issues in seat reservation
1. **Lost update:** two users read the same seat count and both write, one update is lost.
2. **Double booking / overbooking:** the same seat confirmed for two users.
3. **Dirty read:** reading an uncommitted seat status that later rolls back.
4. **Deadlock:** two users each holding a seat and waiting for the other's.

### Q7. Effect of deadlocks on banking applications
1. Transactions **freeze** (wait forever) until the DBMS aborts one victim.
2. Delayed transfers and poor customer experience.
3. Locked accounts block other users.
4. Aborted transactions need rollback and retry, wasting resources.

### Q8. Privileges vs Roles

| Privilege | Role |
|---|---|
| A single right to do an action (SELECT on a table, CREATE TABLE) | A **named group of privileges** |
| Granted one by one to users | Granted to users in one step |
| Hard to manage for many users | Easy administration (change the role, all members updated) |

```sql
GRANT SELECT ON employee TO user1;          -- privilege
CREATE ROLE hr_role;
GRANT SELECT, UPDATE ON employee TO hr_role;
GRANT hr_role TO user1;                     -- role
```

### Q9. Four ACID properties
- **A: Atomicity:** all operations of a transaction happen or none do.
- **C: Consistency:** the database moves from one valid state to another valid state.
- **I: Isolation:** concurrent transactions don't interfere with each other.
- **D: Durability:** once committed, changes survive failures.

### Q10. Role-Based Access Control (RBAC)
Access is given to **roles**, not directly to users. Users get permissions by being assigned a role.
```
 USER ──assigned──> ROLE ──has──> PRIVILEGES ──on──> OBJECTS
 Ravi  ──>  Teller   ──> SELECT, UPDATE on ACCOUNT
 Sita  ──>  Manager  ──> SELECT, UPDATE, DELETE on ACCOUNT + approve loans
```
Benefits: easy management, least privilege, simple to audit.

## Section B (10 Marks Each)

### Q11. Online fund transfer

**a) Transaction involved**
Transfer ₹X from account A to account B:
1. Read balance of A, check it is ≥ X.
2. Debit A: `balance = balance - X`.
3. Credit B: `balance = balance + X`.
4. Log the transaction.
5. COMMIT (or ROLLBACK on failure).
All steps form **one transaction**.

**b) How each ACID property ensures reliability**

| Property | How it helps in fund transfer |
|---|---|
| Atomicity | Debit and credit happen together. If credit fails, debit is rolled back |
| Consistency | Total money (A + B) stays the same; constraints like balance ≥ 0 hold |
| Isolation | Another transaction cannot see or change A's balance in a half-done state |
| Durability | After COMMIT, the transfer survives a crash (redo logs) |

**c) Problems if ACID is violated**

| Violated | Problem |
|---|---|
| Atomicity | Money debited from A but never credited to B (money vanishes) |
| Consistency | Negative balances, total money changes |
| Isolation | Lost updates, dirty reads, wrong balance seen |
| Durability | Committed transfer lost after a crash |

### Q12. Fund transfer with COMMIT/ROLLBACK

**a) Complete transaction**
```sql
BEGIN
  UPDATE account SET balance = balance - 5000 WHERE account_no = 101;
  UPDATE account SET balance = balance + 5000 WHERE account_no = 102;
  COMMIT;
EXCEPTION
  WHEN OTHERS THEN
    ROLLBACK;
    RAISE;
END;
/
```

**b) System crash after the first update**
- The debit was done in memory/log but the transaction **never committed**.
- On restart, DBMS recovery sees the transaction as incomplete and **undoes** it using the undo/rollback log.
- Account 101 gets its ₹5000 back. Result: no money lost.

**c) How DBMS maintains consistency**
1. **Atomicity via transaction logs:** undo uncommitted work, redo committed work.
2. **Write-ahead logging (WAL):** log is written before data changes.
3. **Constraints** (CHECK balance ≥ 0) are enforced before commit.
4. **Locks** keep other transactions away from the rows during the transfer.
5. **Recovery manager** replays the log after a crash.

### Q13. Two users updating the same account

**a) Concurrency problem**
Both read the same balance, each computes a new value and writes it. The later write overwrites the earlier one, so one update is **lost** (the **Lost Update** problem).

Example: balance = 1000. T1 deposits 500, T2 withdraws 200.
```
T1: Read(bal)=1000
T2: Read(bal)=1000
T1: Write(bal=1500)
T2: Write(bal=800)    ← overwrites T1, final should have been 1300
```

**b) Problems**

| Problem | Meaning | Example |
|---|---|---|
| **Lost Update** | Two transactions overwrite each other's update | Above example, T1's deposit lost |
| **Dirty Read** | T2 reads data written by T1 that is **not yet committed**, and T1 later rolls back | T1 sets bal=5000 (uncommitted), T2 reads 5000, T1 rolls back, T2 used an invalid value |
| **Non-repeatable Read** | T1 reads the same row twice and gets **different values** because T2 updated and committed in between | T1 reads bal=1000, T2 sets 1200 and commits, T1 reads 1200 |

**c) How concurrency control solves them**
1. **Locking:** shared lock (S) for read, exclusive lock (X) for write. T2 must wait until T1 releases X, so there is no lost update.
2. **Two-Phase Locking (2PL):** growing phase (acquire locks), shrinking phase (release), guarantees serializability.
3. **Isolation levels:** READ COMMITTED prevents dirty reads, REPEATABLE READ prevents non-repeatable reads, SERIALIZABLE prevents all.
4. **Timestamp ordering / MVCC:** each transaction works on a consistent snapshot, conflicts are detected by timestamps/versions.

### Q14. Deadlock: T1 locks A, waits B. T2 locks B, waits A.

**a) Wait-For Graph**
```
   T1 ─────waits for (B)─────> T2
   ^                            │
   └──────waits for (A)─────────┘
```
Edge T1 → T2 means T1 waits for a resource held by T2. The graph has a **cycle** (T1 → T2 → T1), so a deadlock exists.

**b) How deadlock occurs**

| Step | T1 | T2 |
|---|---|---|
| 1 | Lock(A) granted | |
| 2 | | Lock(B) granted |
| 3 | Lock(B) → **waits** (T2 holds B) | |
| 4 | | Lock(A) → **waits** (T1 holds A) |

Neither can proceed. Four conditions: mutual exclusion, hold and wait, no preemption, circular wait.

**c) Prevention and detection**
- **Prevention:**
  1. Lock all resources at once (conservative 2PL), removes hold-and-wait.
  2. Impose a fixed locking order (always A then B), removes circular wait.
  3. **Wait-Die / Wound-Wait** schemes using timestamps.
  4. Timeouts on lock waits.
- **Detection:** the DBMS builds the Wait-For Graph periodically and checks for a **cycle**.

**d) Recovery**
1. Choose a **victim** (youngest, least work done, fewest locks).
2. **Abort and roll back** the victim, releasing its locks.
3. The other transaction proceeds; the victim is **restarted**.
4. Avoid starvation by not always choosing the same victim.

### Q15. Schedule analysis
The table is read as: T1 Read(A), T2 Read(A), T1 Write(A), T2 Write(A) (steps 1 to 4).

| Time | T1 | T2 |
|---|---|---|
| 1 | Read(A) | |
| 2 | | Read(A) |
| 3 | Write(A) | |
| 4 | | Write(A) |

**a) Concurrency problem:** **Lost Update.** T2 never saw T1's write, and its own write at step 4 overwrites T1's update.

**b) Serializable?** **No.**
Conflicts (precedence graph):
- R1(A) before W2(A), so T1 → T2.
- R2(A) before W1(A), so T2 → T1.

The precedence graph has a **cycle (T1 ⇄ T2)**, so the schedule is **not conflict serializable**, and it equals neither serial order T1→T2 nor T2→T1.

**c) Suitable locking strategy:** **Strict Two-Phase Locking (2PL)** with an exclusive lock on A before writing (and ideally before reading when an update will follow, e.g. `SELECT ... FOR UPDATE`).

**d) How the issue is avoided**
- T1 takes X-lock on A, reads and writes it.
- T2 requests a lock on A and **waits**.
- T1 commits and releases the lock; T2 then reads the **updated** value and writes.
- The result is equivalent to serial order T1 → T2, so no update is lost.

### Q16. Railway ticket booking: 1 seat left

**a) Problem:** a **Lost Update / race condition** (also called a write-write conflict / overbooking) caused by two transactions reading the same availability and both booking.

**b) Step-by-step**
1. Seats available = 1.
2. User A reads availability = 1.
3. User B reads availability = 1 (A hasn't updated yet).
4. A books: sets seats = 0, creates ticket.
5. B (still believes 1) books: sets seats = 0, creates another ticket.
6. Two tickets issued for one seat, overbooking.

**c) Transaction schedule**

| Time | User A (T1) | User B (T2) |
|---|---|---|
| 1 | Read(seats) → 1 | |
| 2 | | Read(seats) → 1 |
| 3 | seats = 1 − 1 = 0 | |
| 4 | Write(seats = 0), Insert ticket | |
| 5 | Commit | |
| 6 | | seats = 1 − 1 = 0 (stale value) |
| 7 | | Write(seats = 0), Insert ticket |
| 8 | | Commit, **duplicate booking** |

**d) How locking prevents it**
- A takes an **exclusive lock** on the seat row when it reads for booking (`SELECT ... FOR UPDATE`).
- B's request for the same row **waits**.
- After A commits (seats = 0), B gets the lock, reads seats = 0, and gets "No seats available".

**e) Optimistic vs Pessimistic**

| Aspect | Optimistic | Pessimistic |
|---|---|---|
| Idea | No lock while working; verify at commit | Lock the seat as soon as it's read |
| Handling the scenario | Each row has a version. A and B both read version 5. A commits first (version → 6). B's commit finds version ≠ 5, so it **fails** and B is told to retry/try another seat | A locks the row. B **waits**, then sees seats = 0 |
| Pros | High throughput, no waiting | No failed commits, strongest safety |
| Cons | Retries under heavy contention | Waiting, risk of deadlock, locks held during user think-time |

**f) Most appropriate technique:** **Pessimistic locking at the final confirm/payment step** (short lock on the seat row, with a timeout), **combined with optimistic checks for browsing/searching** seat availability.
Justification: seat inventory is a contended, high-value resource where a wrong booking costs money and trust. Short pessimistic locks guarantee no double-booking, while optimistic reads keep browsing fast.

**g) Impact of such issues**
- **Customers:** double-booked passengers, cancelled tickets, anger, loss of trust.
- **Business:** refunds, compensation, reputation damage, support cost, possible legal complaints, and lost future sales.
- Incorrect inventory data also leads to bad planning.

### Q17. PL/SQL: Employee database
Assume EMPLOYEE(EmpID, EmpName, DeptID, Salary) where Salary is monthly.

**a) Function: annual salary**
```sql
CREATE OR REPLACE FUNCTION annual_salary (p_monthly IN NUMBER)
RETURN NUMBER
IS
BEGIN
  RETURN p_monthly * 12;
END annual_salary;
/

-- Usage
SELECT EmpName, annual_salary(Salary) AS yearly_salary FROM employee;
```

**b) Cursor: employee details department-wise**
```sql
SET SERVEROUTPUT ON;
DECLARE
  CURSOR c_emp IS
    SELECT DeptID, EmpID, EmpName, Salary
    FROM employee
    ORDER BY DeptID, EmpName;
  v_prev_dept employee.DeptID%TYPE := NULL;
BEGIN
  FOR r IN c_emp LOOP
    IF v_prev_dept IS NULL OR r.DeptID <> v_prev_dept THEN
      DBMS_OUTPUT.PUT_LINE('--- Department: ' || r.DeptID || ' ---');
      v_prev_dept := r.DeptID;
    END IF;
    DBMS_OUTPUT.PUT_LINE(r.EmpID || ' ' || r.EmpName || ' ' || r.Salary);
  END LOOP;
END;
/
```
The cursor FOR loop opens the cursor, fetches each row into `r`, and closes the cursor automatically. The same can be done manually with `OPEN`, `FETCH ... INTO`, `EXIT WHEN c_emp%NOTFOUND`, `CLOSE`.

**c) When cursors are preferred over ordinary SQL**
1. **Row-by-row processing** needing different logic per row.
2. **Procedural logic** inside PL/SQL (IF/ELSE per record, calling procedures for each row).
3. **Report formatting** with group headers/totals as above.
4. When each row must trigger **separate actions** (send notification, insert into multiple tables).
Note: set-based SQL is faster for bulk operations, so cursors only when row-wise logic is truly needed.

### Q18. Trigger for withdrawal logging
Assume ACCOUNT(AccNo, Balance) and a log table.

```sql
CREATE TABLE txn_log (
  LogID    NUMBER PRIMARY KEY,
  AccNo    NUMBER,
  TxnType  VARCHAR2(20),
  Amount   NUMBER(12,2),
  TxnDate  DATE
);

CREATE SEQUENCE txn_log_seq START WITH 1 INCREMENT BY 1;
```

**a) Trigger**
```sql
CREATE OR REPLACE TRIGGER trg_withdrawal_log
AFTER UPDATE OF balance ON account
FOR EACH ROW
WHEN (NEW.balance < OLD.balance)
BEGIN
  INSERT INTO txn_log (LogID, AccNo, TxnType, Amount, TxnDate)
  VALUES (txn_log_seq.NEXTVAL, :NEW.AccNo, 'WITHDRAWAL',
          :OLD.balance - :NEW.balance, SYSDATE);
END;
/
```
- `FOR EACH ROW` makes it a row-level trigger, so `:OLD` and `:NEW` hold the row's values before and after the update.
- The `WHEN` clause fires it only when the balance **decreases** (a withdrawal).

Test:
```sql
UPDATE account SET balance = balance - 2000 WHERE AccNo = 101;
```
A row is automatically added to TXN_LOG.

**b) BEFORE vs AFTER triggers**

| BEFORE | AFTER |
|---|---|
| Fires **before** the DML executes | Fires **after** the DML executes |
| Can **modify `:NEW` values** (e.g. set defaults, validate) | Cannot change `:NEW` values (the change already happened) |
| Used for validation and data correction | Used for logging, auditing, and cascading updates |

**c) Advantages and limitations**
- **Advantages:** automatic enforcement of business rules, automatic auditing/logging, consistency, no need to change application code, centralized logic.
- **Limitations:** hidden logic (hard to debug), performance overhead on every DML, can cause cascading triggers or infinite loops, difficult to test and maintain, and a poorly written trigger can block DML.

### Q19. Confidential employee information

**a) Authentication vs Authorization**

| Authentication | Authorization |
|---|---|
| **Who are you?** Verifies identity | **What can you do?** Decides access rights |
| Username/password, OTP, biometrics | GRANT/REVOKE privileges, roles |
| Happens first | Happens after authentication |

**b) Privileges vs Roles**

| Privilege | Role |
|---|---|
| Individual right to do an action or access an object | Named collection of privileges |
| Granted to each user separately | Granted to many users at once |
| Harder to manage | Easy to manage and revoke |

**c) RBAC**
- Define roles (HR_MANAGER, EMPLOYEE, AUDITOR), assign privileges to roles, then assign roles to users.
- Example: HR_MANAGER can SELECT/UPDATE salary, EMPLOYEE can only see own record, AUDITOR has read-only access.
- Supports **least privilege** and **separation of duties**, and makes auditing simple.

**d) Security measures**
1. Strong authentication (passwords, MFA).
2. RBAC with least privilege.
3. **Encryption** of sensitive columns (salary, ID numbers) and connections (SSL/TLS).
4. **Views** to hide confidential columns.
5. **Auditing and monitoring** of access.
6. Regular **backups**, patching, firewall.
7. Protection against **SQL injection** (prepared statements).

### Q20. SQL Injection

Query: `SELECT * FROM USERS WHERE USERNAME='user' AND PASSWORD='password';`

**a) How SQL injection occurs**
The application builds the query by **concatenating user input directly into the SQL string**. An attacker enters SQL code as input, which changes the query's meaning because the DB cannot tell data from code.

**b) Demonstration**
Attacker enters: Username = `admin' --` (or `' OR '1'='1`), any password.

Built query:
```sql
SELECT * FROM USERS WHERE USERNAME='admin' --' AND PASSWORD='xyz';
```
`--` comments out the password check, logging in as admin without a password.

Another:
```sql
SELECT * FROM USERS WHERE USERNAME='' OR '1'='1' AND PASSWORD='' OR '1'='1';
```
`'1'='1'` is always true, so the query returns all users and login succeeds.

**c) Prevention**
1. **Prepared statements / parameterized queries** (bind variables), the best defence:
   ```sql
   SELECT * FROM users WHERE username = :1 AND password_hash = :2;
   ```
2. **Input validation** and sanitization (whitelist allowed characters).
3. **Stored procedures** with bound parameters.
4. **Least privilege:** the app's DB account should not have DROP or admin rights.
5. **Hash passwords** (never store plain text).
6. Hide detailed **error messages**; use a Web Application Firewall (WAF); use an ORM.

**d) Impact on organizations**
1. **Data breach:** theft of customer, financial, and personal data.
2. Data modification or deletion (e.g. `DROP TABLE`).
3. Unauthorized admin access, system takeover.
4. Financial loss, legal penalties, regulatory fines.
5. Loss of reputation and customer trust, plus downtime and recovery costs.

---

# UNIT 4

## Section A (2 Marks Each)

### Q1. B-tree vs Hash indexing

| B-tree index | Hash index |
|---|---|
| Balanced tree, keys kept **sorted** | Hash function maps key to a bucket |
| Supports **equality and range** queries (`=`, `<`, `>`, `BETWEEN`) and ORDER BY | Supports **equality only** (`=`), no range queries |
| Search time O(log n) | Average search time O(1) |
| Default index in most RDBMS | Used for exact-match lookups (key-value, in-memory tables) |

### Q2. SQL vs NoSQL

| SQL (Relational) | NoSQL |
|---|---|
| Fixed schema, tables with rows/columns | Flexible/dynamic schema (documents, key-value, graph, column) |
| Vertical scaling (mainly) | Horizontal scaling (sharding) |
| Strong ACID, complex joins | Often BASE / eventual consistency, few joins |
| Best for structured, transactional data (banking) | Best for large, unstructured, fast-changing data (social media) |
| Examples: Oracle, MySQL, PostgreSQL | Examples: MongoDB, Cassandra, Redis, Neo4j |

### Q3. Document stores vs Key-value stores

| Document store | Key-value store |
|---|---|
| Stores data as JSON/BSON **documents** with nested fields | Stores simple **key → value** pairs |
| Value structure is known, so you can **query inside** the document | Value is opaque, lookup is **by key only** |
| Richer queries and indexes | Extremely fast, simple |
| MongoDB, CouchDB | Redis, DynamoDB (key-value mode) |

### Q4. Advantages of cloud databases
1. **Scalability:** scale up/down on demand (pay as you grow).
2. **Cost-effective:** pay-per-use, no hardware purchase.
3. **High availability and backup:** automatic replication, backup, disaster recovery.
4. **Accessibility:** accessed from anywhere, managed patching and maintenance.

### Q5. Data lake vs Data warehouse

| Data Lake | Data Warehouse |
|---|---|
| Stores **raw** data (structured, semi-structured, unstructured) | Stores **processed, structured** data |
| **Schema-on-read** | **Schema-on-write** |
| Used by data scientists, ML | Used by business analysts, BI reports |
| Cheap storage (e.g. S3) | More expensive, optimized for fast queries |

### Q6. NoSQL databases for recommendation systems
- **Graph database (Neo4j, Amazon Neptune):** best for relationship-based recommendations ("friends who bought this").
- **Document store (MongoDB):** stores user profiles and preferences.
- **Wide-column (Cassandra):** handles huge interaction/history data at scale.
- **Key-value (Redis):** caches real-time recommendations.

### Q7. Performance bottlenecks in large-scale databases
1. **Disk I/O** (full scans, slow storage).
2. **Missing or poor indexes**, bad query design.
3. **Lock contention / concurrency** under heavy load.
4. **Network latency** and limited bandwidth.
5. **CPU/memory limits** (single server).
6. **Large joins and sorts**, outdated statistics.

### Q8. Horizontal vs Vertical scaling

| Horizontal (scale-out) | Vertical (scale-up) |
|---|---|
| **Add more machines** (nodes/shards) | **Add more power** (CPU, RAM, disk) to one machine |
| Almost unlimited scale, fault tolerant | Hardware limit, single point of failure |
| Complex to manage | Simple |
| Typical for NoSQL (MongoDB, Cassandra) | Typical for traditional RDBMS |

### Q9. Query optimization with an example
**Query optimization** is choosing the most efficient execution plan for a query (done by the optimizer).

Example: `SELECT * FROM student WHERE roll_no = 105;` on 1 million rows.
- **Before:** full table scan, reads all rows.
- **Optimized:** create `CREATE INDEX idx_roll ON student(roll_no);`, the optimizer uses an **index scan** and reads only the needed block(s).

Other techniques: select only required columns, use joins efficiently, update statistics, check the plan with `EXPLAIN PLAN`.

### Q10. B-Tree vs Hash indexing (difference)

| Point | B-Tree | Hash |
|---|---|---|
| Structure | Balanced, sorted tree | Hash table of buckets |
| Range queries | Supported | Not supported |
| Sorting (ORDER BY) | Supported | Not supported |
| Equality search | O(log n) | O(1) average |
| Collision problem | None | Possible (bucket overflow) |
| Best use | General-purpose indexing | Exact-match lookups |

### Q11 (Section A). Purpose of ETL in data warehousing
**ETL = Extract, Transform, Load.**
1. **Extract:** pull data from multiple sources (databases, files, apps).
2. **Transform:** clean, remove duplicates, convert formats, apply business rules, aggregate.
3. **Load:** store the cleaned data into the data warehouse.

Purpose: gives the warehouse **consistent, accurate, integrated** data from different sources, ready for analysis and reporting.

## Section B (10 Marks Each)

### Q11 (Section B). CUSTOMER table with 10 million records

**a) Why performance degrades with data volume**
1. **Full table scans** read more rows and blocks as data grows.
2. More **disk I/O**, and data no longer fits in memory (buffer cache).
3. **Large indexes/joins/sorts** need more CPU and temp space.
4. More **concurrent users** cause lock contention.
5. **Stale statistics** make the optimizer choose bad plans.

**b) Role of execution plans**
An **execution plan** shows how the DBMS will run a query: access method (full scan/index scan), join order, join method, estimated cost and rows.
- Helps find **bottlenecks** (e.g. TABLE ACCESS FULL on a huge table).
- Lets us compare **before and after** tuning.
```sql
EXPLAIN PLAN FOR
SELECT * FROM customer WHERE city = 'Delhi';

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
```

**c) How indexes improve execution**
A B-tree index on the search column lets the DB **traverse the tree (O(log n))** to find matching row pointers directly instead of scanning all 10M rows. This cuts I/O and CPU, especially for selective queries (WHERE, JOIN, ORDER BY).

**d) Optimizing `SELECT * FROM CUSTOMER WHERE CITY='Delhi';`**
1. **Create an index:** `CREATE INDEX idx_customer_city ON customer(city);`
2. **Avoid `SELECT *`:** select only needed columns (`SELECT CustID, Name FROM customer ...`).
3. **Limit the rows:** `FETCH FIRST 100 ROWS ONLY` (pagination).
4. **Partitioning** the table (e.g. by city/region) so only one partition is scanned.
5. **Gather statistics** so the optimizer picks the index.
6. **Caching** frequent results (materialized view or application cache).

### Q12. Migrating a university database to the cloud

**a) Challenges**
1. **Data security and privacy** (student records, compliance).
2. **Downtime and data transfer** (large volume, network speed).
3. **Compatibility:** schema/feature differences, application changes.
4. **Cost management:** unexpected usage bills.
5. **Vendor lock-in** and dependency on internet connectivity.
6. **Staff skills** and training.

**b) Comparison**

| Feature | AWS RDS | Azure SQL Database | Google BigQuery |
|---|---|---|---|
| Type | Managed relational DB service (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB) | Managed SQL Server (PaaS) | Serverless **data warehouse** for analytics |
| Best for | OLTP apps, flexible engine choice | OLTP, Microsoft/.NET ecosystem | Large-scale analytics/reporting, not transactional apps |
| Scaling | Vertical + read replicas | Vertical + elastic pools | Automatic, massive |
| Pricing | Instance-based | DTU/vCore-based | Pay per query/storage |
| Backup/HA | Automated backups, Multi-AZ | Built-in backup, geo-replication | Fully managed |

**c) Suggested solution:** **Amazon RDS** (e.g. MySQL/PostgreSQL), since a student database is a transactional (OLTP) workload and RDS offers easy lift-and-shift with automatic backup, Multi-AZ availability and flexible engines. If the university already runs on Microsoft SQL Server, **Azure SQL** is the better fit. BigQuery is not suitable for the main student system, but it can be added later for analytics.

**d) Benefits of cloud storage and management**
1. Automatic **backup, patching, and updates**.
2. **Scalability** on demand and pay-as-you-go pricing.
3. **High availability** and disaster recovery.
4. Built-in **security** features (encryption, access control).
5. Access from anywhere, lower hardware and admin cost.

### Q13. Bank with 100 million customers

**a) Potential bottlenecks**
1. **Full scans** on huge transaction tables (balance enquiry, search, history).
2. **Hot spots/lock contention** on popular accounts.
3. **Disk I/O and memory** limits on a single server.
4. **Slow joins and sorts** for transaction history.
5. **Network and connection overload** at peak hours.

**b) Indexing strategies**
- **Primary key index** on AccountNo, CustomerID.
- **B-tree index** on search columns (Name, PhoneNo, Email) for account search.
- **Composite index** `(AccountNo, TxnDate)` for transaction history (filter + sort in one index).
- **Covering index** that contains all selected columns (avoids table access).
- Avoid over-indexing (write cost).
```sql
CREATE INDEX idx_txn_acc_date ON transactions(AccountNo, TxnDate);
```

**c) How query optimization improves response time**
1. The optimizer picks **index scans** instead of full scans.
2. Queries select **only needed columns** and use **pagination** (last 10 transactions).
3. **Up-to-date statistics** lead to correct join order and method.
4. **Execution plan analysis** removes slow steps.
5. Result: fewer I/O operations, so lower latency.

**d) Techniques for large-scale workloads**
1. **Partitioning** transaction tables by date/range.
2. **Sharding** (horizontal scaling) across servers by customer/account ID.
3. **Read replicas** for balance enquiries, primary for writes.
4. **Caching** (Redis) for frequent balance lookups.
5. **Archiving** old transactions to cheaper storage.
6. **Load balancing**, connection pooling.

### Q14. Social networking platform

**a) Why a relational database may not be ideal**
1. **Rigid schema:** frequent changes (new post types, reactions) need costly schema changes.
2. **Joins are expensive** at scale (users, posts, comments, likes, followers).
3. **Horizontal scaling is hard** for RDBMS; billions of likes/comments need sharding.
4. **Unstructured data** (images, hashtags, nested comments) fits poorly in tables.
5. High read/write volume needs very low latency.

**b) NoSQL document structure for posts (MongoDB)**
```json
{
  "_id": "post_1001",
  "user": { "userId": "u501", "name": "Riya", "avatar": "riya.jpg" },
  "content": "Beautiful day at India Gate!",
  "media": ["img1.jpg"],
  "hashtags": ["#delhi", "#travel"],
  "createdAt": "2026-12-01T10:30:00Z",
  "likeCount": 245,
  "likedBy": ["u7", "u9", "u12"],
  "comments": [
    { "userId": "u7", "text": "Awesome!", "time": "2026-12-01T10:45:00Z" },
    { "userId": "u9", "text": "Nice pic", "time": "2026-12-01T11:00:00Z" }
  ]
}
```
The post, its likes and comments are stored together in one document, so one read fetches everything.

**c) Advantages of NoSQL for social media**
1. **Flexible schema** for changing features.
2. **Horizontal scalability** to handle millions of users.
3. **High performance** reads and writes (no heavy joins).
4. Handles **unstructured/semi-structured data** (JSON, media metadata).
5. High availability through replication.

**d) Limitations of NoSQL**
1. **Weaker consistency** (eventual consistency in many systems).
2. **No standard query language**, so a learning curve.
3. **Complex joins/transactions** are limited or less efficient.
4. **Data duplication** (denormalization) makes updates harder.
5. Less mature tooling than SQL for reporting.

### Q15. MongoDB design: Online Shopping System

**a) Document structures**
```js
// customers
{ _id: "C101", name: "Aman Kumar", email: "aman@mail.com",
  addresses: [ { type: "home", city: "Delhi", pin: "110001" } ] }

// products
{ _id: "P201", name: "Wireless Mouse", category: "Electronics",
  price: 799, stock: 120, specs: { brand: "Logi", color: "Black" } }

// orders (items embedded, customer referenced)
{ _id: "O301", customerId: "C101", orderDate: ISODate("2026-12-01"),
  items: [ { productId: "P201", name: "Wireless Mouse", qty: 2, price: 799 } ],
  total: 1598, status: "Shipped" }

// payments (referenced from order)
{ _id: "PAY401", orderId: "O301", method: "UPI", amount: 1598,
  status: "Success", paidAt: ISODate("2026-12-01T10:15:00Z") }
```
Insert example: `db.customers.insertOne({ _id: "C101", name: "Aman Kumar" })`

**b) Embedding vs Referencing**

| Embedding | Referencing |
|---|---|
| Related data stored **inside** the parent document | Related data in a **separate collection**, linked by `_id` |
| One read gets everything (fast) | Needs a second query or `$lookup` |
| Data duplication, harder to update shared data | No duplication, single source of truth |
| Good for "contains" and small, bounded data (order items) | Good for large/growing or shared data (customer, product) |
| Document size limit is 16 MB | No size problem |

```js
// $lookup to join orders with customers
db.orders.aggregate([
  { $lookup: { from: "customers", localField: "customerId",
               foreignField: "_id", as: "customer" } }
])
```
In this design, order items are **embedded**; customer, product and payment are **referenced**.

**c) Schema flexibility**
- Documents in the same collection can have **different fields** (a "Book" product has `author`, a "Mobile" has `ram`).
- New fields can be added **without altering the collection** or downtime.
- Supports nested/array data directly.
- Optional schema validation can still be enforced when needed.

**d) Comparison with relational design**

| Aspect | MongoDB | Relational |
|---|---|---|
| Schema | Flexible | Fixed |
| Order + items | One document (embedded) | Two tables (ORDERS, ORDER_ITEMS) joined |
| Joins | `$lookup` (limited) | Native, powerful |
| Scaling | Horizontal (sharding) | Mostly vertical |
| Transactions | Supported but heavier | Strong ACID by default |
| Data integrity | App-level mostly (no FK checks) | FK constraints enforced by DB |

### Q16. Social media platform with 50M users migrating to MongoDB Atlas

**a) Limitations of the relational database here**
1. **Slow at peak hours:** heavy joins across users, posts, comments, likes.
2. **Unstructured data** (media, hashtags, notifications) fits poorly in tables.
3. **Frequent schema changes** need costly ALTER operations and downtime.
4. **Scaling issues:** vertical scaling hits limits and costs rise sharply; sharding an RDBMS is complex.
5. Real-time notifications need very fast writes that strain the RDBMS.

**b) Why a document database is more suitable**
1. **Flexible schema** supports changing features.
2. **Embedded data** (post + comments) means one read, no joins.
3. Native **JSON** handling of semi-structured data.
4. Built-in **sharding and replication** for scale and availability.
5. Fast reads/writes, good for real-time workloads.

**c) Document structure for posts and comments**
Use the **subset pattern**: embed the most recent comments and keep all comments in a separate collection (comment counts can grow unbounded).
```js
// posts
{ _id: "P1", userId: "U10", text: "Hello world", media: ["pic.jpg"],
  createdAt: ISODate("2026-12-01T09:00:00Z"), likeCount: 1500,
  recentComments: [
    { commentId: "C1", userId: "U20", text: "Nice!", at: ISODate("2026-12-01T09:05:00Z") }
  ],
  commentCount: 320 }

// comments (all comments, referenced by postId)
{ _id: "C1", postId: "P1", userId: "U20", text: "Nice!",
  at: ISODate("2026-12-01T09:05:00Z") }
```
Index on `comments.postId` for fast retrieval.

**d) How horizontal scaling improves performance**
- Data is split across many servers using **sharding** (e.g. shard key `userId`), so each server handles a **fraction of the data and load**.
- More users, add more nodes, with **parallel reads/writes** and no single bottleneck.
- Replication gives **fault tolerance** and read scaling.
- Avoids the hardware ceiling of vertical scaling.

**e) Cloud services to support the architecture**
- **MongoDB Atlas** (managed MongoDB with auto-sharding, backups) on AWS/Azure/GCP.
- **Object storage** for images/videos: Amazon S3, Azure Blob, Google Cloud Storage.
- **Caching:** Redis (Amazon ElastiCache) for hot data and notifications.
- **Messaging/real-time:** Kafka, AWS SNS/SQS, Firebase for notifications.
- **CDN** (CloudFront) for media delivery, **load balancers** for traffic.
- **Analytics:** BigQuery / Redshift.

**f) NoSQL (MongoDB) vs traditional SQL**

| Aspect | MongoDB (NoSQL) | SQL |
|---|---|---|
| Schema | Flexible | Fixed |
| Scalability | Horizontal | Vertical |
| Data model | Documents | Tables |
| Joins | Limited | Strong |
| Consistency | Tunable | Strong ACID |
| Fit for this app | High, large-scale, changing data | Better for complex transactional/relational data |

### Q17. Global streaming company

**a) Database requirements**
1. **High scalability** (millions of concurrent users).
2. **Low latency** reads/writes for real-time recommendations.
3. **Global availability** with multi-region replication.
4. Support for **semi-structured/unstructured data** (logs, device info).
5. **Fault tolerance**, handling of huge write volume (viewing history, search logs).

**b) Suitable NoSQL models**

| Data | NoSQL model | Example |
|---|---|---|
| User profiles, device info | Document store | MongoDB, DynamoDB |
| Viewing history, search logs (huge writes) | Wide-column | Cassandra |
| Real-time recommendations, sessions, cache | Key-value | Redis |
| "Users who watched X also watched Y" | Graph | Neo4j, Neptune |

**c) How distributed storage improves scalability**
1. Data is **partitioned/sharded** across many nodes, so the load is shared.
2. **Replication** across regions gives availability and low latency (users read from the nearest replica).
3. Add nodes to scale out with no downtime.
4. **No single point of failure**, so a node failure doesn't stop the service.

**d) Role of cloud databases and data warehousing**
- **Cloud databases** provide elastic scaling, global replication, managed backup, so the system handles traffic spikes.
- **Data warehouse** (BigQuery, Redshift, Snowflake) stores historical, cleaned viewing data (via **ETL**) for **analytics**: trends, popular content, user behaviour.
- Insights feed the **recommendation models**, which are served in real time from NoSQL/cache.
- Together: NoSQL for **real-time serving**, warehouse for **batch analytics and ML training**.

### Q18. Organization with mobile apps, websites, IoT, CRM data

**a) Using a Data Lake**
- Dump **raw data** from all sources (app logs, clickstreams, IoT sensor streams, CRM exports) in its original format into cheap storage (Amazon S3, Azure Data Lake).
- Keeps structured, semi-structured and unstructured data together (**schema-on-read**).
- Used for data science, machine learning, and exploratory analysis (e.g. predict device failures from IoT data).

**b) Using a Data Warehouse**
- Use **ETL** to extract from CRM, web/app databases, clean, and load into a structured warehouse (Redshift, BigQuery, Snowflake) using star schema.
- Business teams run **SQL reports and dashboards** (monthly sales, customer segments).
- Data is consistent, trusted, and fast to query.

**c) Comparison**

| Basis | Data Lake | Data Warehouse |
|---|---|---|
| Data type | Raw, all formats | Processed, structured |
| Schema | Schema-on-read | Schema-on-write |
| Users | Data scientists, engineers | Business analysts |
| Cost | Low storage cost | Higher cost |
| Purpose | ML, exploration, big data | BI, reporting |
| Flexibility | Very high | Limited, rigid |

**d) Recommended solution:** a **combined (lakehouse) approach**: a **Data Lake as the central landing zone** for all raw data (IoT/app data is high volume and unstructured), with a **Data Warehouse on top for cleaned, curated business analytics**.
Justification: the lake handles variety and volume cheaply and supports ML, while the warehouse gives fast, reliable reporting for decision makers.

### Q19. Netflix: billions of interactions daily

**a) Why NoSQL is preferred**
1. **Massive scale and write volume** (billions of events) handled by horizontal scaling.
2. **Flexible schema** for varied interaction data (play, pause, rating, search).
3. **Low latency** reads for personalization.
4. **High availability** and multi-region replication, no single point of failure.
5. RDBMS joins/transactions would be too slow and costly at this scale.

**b) NoSQL type for recommendation systems**
- **Graph databases** (Neo4j) for relationship-based recommendations.
- **Wide-column stores (Cassandra)** for storing user viewing history/interactions at scale (Netflix is known to use Cassandra).
- **Key-value stores** (Redis/DynamoDB) for serving precomputed recommendations quickly.

**c) Scalability requirements**
1. **Horizontal scalability:** add nodes as users grow.
2. **High throughput** for writes and reads.
3. **Elasticity** to handle peak times (new releases).
4. **Low latency** worldwide.
5. **Fault tolerance** and **geo-replication** across regions.

**d) How distributed storage supports large-scale operations**
- Data is **sharded** across many servers using a partition key (e.g. userId), spreading load evenly.
- **Replicated** (e.g. 3 copies) across data centers for durability and availability.
- Reads go to the **nearest replica**, giving low latency.
- Servers work **in parallel**, so throughput grows linearly with nodes.
- If a node fails, replicas serve requests, so no downtime.

### Q20. YouTube

**a) Challenges of storing massive data**
1. **Huge volume:** petabytes of video, comments, likes, watch history.
2. **High velocity:** millions of uploads, views, likes per second.
3. **Variety:** video files plus structured and semi-structured metadata.
4. **Low latency** needed worldwide (instant playback and search).
5. **Availability and fault tolerance**, consistency across regions.
6. **Cost** of storage and bandwidth.

**b) Role of NoSQL databases**
- Store **metadata, comments, likes, profiles, watch history** with flexible schemas.
- **Scale horizontally** across thousands of servers.
- Provide fast reads/writes for counters (likes/views) and history.
- Types used: **wide-column** (watch history), **document** (profiles/video metadata), **key-value** (caching), **graph** (recommendations, subscriptions).

**c) How distributed databases improve performance**
1. **Sharding** spreads data and load across nodes (parallel processing).
2. **Replication** gives high availability and nearest-location reads.
3. **Geo-distribution** places data close to users, so lower latency.
4. **Load balancing** avoids hot nodes.
5. Failures are tolerated automatically.

**d) Suitable cloud services**
- **Storage:** Google Cloud Storage (videos), with a **CDN** for delivery (Cloud CDN).
- **Databases:** Cloud Bigtable (watch history, huge scale), Firestore / MongoDB Atlas (metadata), Cloud Spanner (globally consistent data).
- **Analytics:** BigQuery for analytics and recommendations.
- **Caching:** Memorystore (Redis).
- **Streaming/processing:** Pub/Sub, Dataflow.
- Equivalent services exist on AWS (S3, DynamoDB, Redshift, CloudFront) and Azure (Blob Storage, Cosmos DB, Synapse).

---

*End of Question Bank Solutions*
