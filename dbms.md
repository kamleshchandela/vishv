# DBMS Theory Question Bank – Complete Answers

**Subject:** Database Management System (DBMS)  
**Sections:** B (3 Marks) and C (6 Marks)  
**Database:** PostgreSQL / Standard SQL

---

# Section B: 3-Mark Questions (40)

### 1. Define entity, attribute and relationship in the ER model.

- **Entity:** A real-world object that can be identified, such as Student or Employee.
- **Attribute:** A property of an entity, such as Student_ID, Name or Age.
- **Relationship:** An association between two or more entities, such as Student enrolls in Course.

**Example:** A Student enrolls in a Course.

### 2. Differentiate between a strong entity and a weak entity.

| Strong Entity | Weak Entity |
|---|---|
| Has its own primary key. | Does not have a complete primary key of its own. |
| Exists independently. | Depends on a strong entity. |
| Represented by a single rectangle. | Represented by a double rectangle. |
| Example: Employee. | Example: Employee_Dependant. |

### 3. Differentiate between DELETE, TRUNCATE and DROP.

| DELETE | TRUNCATE | DROP |
|---|---|---|
| Removes selected or all rows. | Removes all rows. | Removes the entire table. |
| Supports WHERE. | Does not support WHERE. | Removes table structure too. |
| Table remains. | Table remains. | Table no longer exists. |
| DML command. | Commonly classified as DDL. | DDL command. |

**Example:**
```sql
DELETE FROM Student WHERE id = 1;
TRUNCATE TABLE Student;
DROP TABLE Student;
```

### 4. Differentiate between WHERE and HAVING clauses.

| WHERE | HAVING |
|---|---|
| Filters individual rows. | Filters grouped results. |
| Applied before GROUP BY. | Applied after GROUP BY. |
| Normally does not use aggregate conditions. | Can use COUNT(), SUM(), AVG(), etc. |

**Example:**
```sql
SELECT department_id, AVG(salary)
FROM Employee
WHERE salary > 10000
GROUP BY department_id
HAVING AVG(salary) > 30000;
```

### 5. Differentiate between INNER JOIN and LEFT JOIN.

- **INNER JOIN:** Returns only matching records from both tables.
- **LEFT JOIN:** Returns all records from the left table and matching records from the right table. Missing matches are represented by NULL.

```sql
SELECT *
FROM Employee e
INNER JOIN Department d
ON e.dept_id = d.dept_id;
```

```sql
SELECT *
FROM Employee e
LEFT JOIN Department d
ON e.dept_id = d.dept_id;
```

### 6. What is normalization? Why is it needed?

Normalization is the process of organizing database tables to reduce data redundancy and improve data integrity.

**Importance:**
1. Reduces duplicate data.
2. Prevents insertion, deletion and update anomalies.
3. Improves database consistency.
4. Organizes data into meaningful tables.

### 7. Define 2NF and 3NF.

**Second Normal Form (2NF):**
- A table must be in 1NF.
- Every non-prime attribute must depend on the whole candidate key, not just part of a composite candidate key.

**Third Normal Form (3NF):**
- A table must be in 2NF.
- For every non-trivial functional dependency X → A, either X is a super key or A is a prime attribute.

### 8. What is a functional dependency? Give an example.

A functional dependency describes a relationship in which one attribute determines another attribute.

It is represented as X → Y.

**Example:**

`Student_ID → Student_Name`

This means each Student_ID determines a particular Student_Name, assuming Student_ID is unique.

### 9. Define the ACID properties.

ACID properties ensure reliable database transactions.

1. **Atomicity:** A transaction happens completely or not at all.
2. **Consistency:** A transaction maintains database rules and constraints.
3. **Isolation:** Concurrent transactions should not interfere improperly.
4. **Durability:** Committed changes remain saved even after a system failure.

### 10. What is an index? Differentiate between clustered and non-clustered indexes.

An index is a data structure that helps retrieve database records faster.

| Clustered Index | Non-Clustered Index |
|---|---|
| Determines the physical or logical organization of table data, depending on the DBMS. | Maintains a separate index structure containing references to rows. |
| Usually only one clustering order is possible. | Multiple secondary indexes can exist. |
| Useful for range access in clustering order. | Useful for searching other columns. |

**PostgreSQL note:** PostgreSQL does not automatically maintain a clustered index. Its `CLUSTER` command physically reorders a table using an index, but later updates do not preserve that order automatically.

### 11. State two disadvantages of creating too many indexes.

1. Indexes consume additional disk storage.
2. INSERT, UPDATE and DELETE operations become slower because indexes also need maintenance.

Other disadvantage: Excessive indexes increase database maintenance and planning overhead.

### 12. Explain COMMIT, ROLLBACK and SAVEPOINT.

- **COMMIT:** Permanently saves the changes made by a transaction.
- **ROLLBACK:** Cancels uncommitted changes.
- **SAVEPOINT:** Creates a point inside a transaction to which we can roll back partially.

```sql
BEGIN;

UPDATE Account SET balance = balance - 500
WHERE account_id = 1;

SAVEPOINT sp1;

UPDATE Account SET balance = balance + 500
WHERE account_id = 2;

ROLLBACK TO SAVEPOINT sp1;

COMMIT;
```

### 13. What is a transaction? Name its states.

A transaction is a logical unit of database work consisting of one or more operations.

**Transaction states:**
1. Active
2. Partially Committed
3. Committed
4. Failed
5. Aborted
6. Terminated

### 14. What is database clustering?

Database clustering is a technique in which multiple database servers work together to provide high availability, scalability or improved performance.

**Advantages:**
- High availability.
- Fault tolerance.
- Load distribution.
- Better service continuity.

### 15. Differentiate between partitioning and sharding.

| Partitioning | Sharding |
|---|---|
| Divides a table into smaller parts. | Distributes data across multiple database servers. |
| Can happen within one database server. | Usually involves multiple servers or database instances. |
| Simplifies data management and improves query performance. | Helps horizontal scalability. |
| Example: Range partitioning. | Example: Customers divided across servers by region. |

### 16. What is a shard key? Why is its choice important?

A shard key is an attribute used to distribute records across different database shards.

**Importance:**
1. Determines data distribution.
2. Helps balance workload.
3. Reduces cross-shard queries.
4. Avoids uneven data distribution or hotspots.

**Example:** `customer_id` can be used as a shard key.

### 17. Name the types of partitioning (range, list, hash) with one line each.

1. **Range Partitioning:** Divides records according to a range of values, such as dates.
2. **List Partitioning:** Divides records according to specified values, such as states or countries.
3. **Hash Partitioning:** Uses a hash function to distribute records across partitions.

### 18. What is PostgreSQL? Name two of its key features.

PostgreSQL is an open-source, object-relational database management system (ORDBMS).

**Key features:**
1. Supports ACID transactions.
2. Supports advanced SQL features such as JSONB, indexes, CTEs and window functions.

Other features include extensibility, MVCC and foreign keys.

### 19. State the purpose of VACUUM in PostgreSQL.

VACUUM is used to reclaim space occupied by dead tuples and make that space reusable.

**Purposes:**
- Removes obsolete row versions when safe.
- Helps prevent transaction ID wraparound.
- Maintains database health.
- Supports efficient storage management.

`VACUUM ANALYZE` also updates statistics used by the query planner.

### 20. Differentiate between JSON and JSONB in PostgreSQL.

| JSON | JSONB |
|---|---|
| Stores an exact textual representation of JSON. | Stores JSON in a decomposed binary representation. |
| Preserves whitespace and key order. | Does not preserve whitespace or object key order. |
| Re-parses text during processing. | Usually faster for processing and searching. |
| Limited indexing options. | Supports GIN indexing. |

### 21. Name four index types supported by PostgreSQL.

1. B-tree Index
2. Hash Index
3. GiST Index
4. GIN Index

Other supported types include SP-GiST and BRIN.

### 22. State the purpose of EXPLAIN ANALYZE in PostgreSQL.

`EXPLAIN ANALYZE` displays the execution plan of an SQL query and actually executes the query to measure its performance.

**Uses:**
- Identifies slow operations.
- Shows actual execution time.
- Shows actual rows processed.
- Helps optimize SQL queries.

```sql
EXPLAIN ANALYZE
SELECT * FROM Employee
WHERE salary > 30000;
```

### 23. Define microservices architecture.

Microservices architecture is a software development approach in which an application is divided into small, independent services.

Each service performs a specific business function and communicates through APIs or messaging systems.

**Example:** An e-commerce application can have separate user, payment, order and product services.

### 24. What is the role of an API gateway?

An API gateway acts as a single entry point between clients and backend microservices.

**Functions:**
1. Routes client requests to appropriate services.
2. Handles authentication and authorization.
3. Performs rate limiting.
4. Can manage logging and request monitoring.

### 25. Give two differences between monolithic and microservices architecture.

| Monolithic | Microservices |
|---|---|
| Entire application is built as one deployable unit. | Application is divided into independent services. |
| Scaling often requires scaling the whole application. | Individual services can be scaled independently. |
| Tightly coupled components are common. | Services communicate through defined interfaces. |
| Deployment is usually centralized. | Services can be deployed independently. |

### 26. Differentiate between a super key and a candidate key.

- **Super Key:** Any set of one or more attributes that uniquely identifies a row.
- **Candidate Key:** A minimal super key; removing any attribute would make it unable to uniquely identify a row.

**Example:** In `Student(Student_ID, Email, Name)`, if both Student_ID and Email are unique:
- Super keys: `{Student_ID}`, `{Email}`, `{Student_ID, Name}`.
- Candidate keys: `{Student_ID}`, `{Email}`.

### 27. Differentiate between a primary key and a foreign key.

| Primary Key | Foreign Key |
|---|---|
| Uniquely identifies a row. | References a key in another or the same table. |
| Cannot contain NULL. | Can contain NULL unless restricted. |
| Only one primary key constraint per table. | Multiple foreign key constraints can exist. |
| Enforces entity integrity. | Enforces referential integrity. |

### 28. What is cardinality in the ER model? Name its types.

Cardinality describes how many instances of one entity can be associated with instances of another entity.

**Types:**
1. One-to-One (1:1)
2. One-to-Many (1:N)
3. Many-to-One (N:1)
4. Many-to-Many (M:N)

### 29. What is a partial dependency? Give an example.

Partial dependency occurs when a non-prime attribute depends on only a part of a composite candidate key.

**Example:**

`Enrollment(Student_ID, Course_ID, Student_Name, Grade)`

Candidate key: `(Student_ID, Course_ID)`

Functional dependency:

`Student_ID → Student_Name`

Student_Name depends only on part of the composite key, so it is a partial dependency.

### 30. What is a transitive dependency? Give an example.

A transitive dependency occurs when one attribute determines another indirectly through an intermediate attribute.

**Example:**

- `Student_ID → Dept_ID`
- `Dept_ID → Dept_Name`

Therefore:

`Student_ID → Dept_Name`

This is a transitive dependency, assuming the attributes satisfy these functional dependencies.

### 31. State the condition for BCNF. How does it differ from 3NF?

**BCNF:** A relation is in BCNF if, for every non-trivial functional dependency X → Y, X is a super key.

**Difference:**
- 3NF allows a non-super-key determinant when the dependent attribute is prime.
- BCNF requires every non-trivial determinant to be a super key.

BCNF is therefore stricter than 3NF.

### 32. What is a lossless-join decomposition?

A decomposition is lossless if joining the decomposed relations reconstructs exactly the original relation without generating spurious tuples or losing information.

**Example:**

Original relation: `Student(Student_ID, Dept_ID, Dept_Name)`

Decomposed into:
- `Student(Student_ID, Dept_ID)`
- `Department(Dept_ID, Dept_Name)`

Joining these relations using Dept_ID reconstructs the original relation when Dept_ID identifies a department.

### 33. What is dependency preservation in decomposition?

A decomposition is dependency-preserving if all original functional dependencies can be enforced by checking the decomposed relations individually, without requiring a join.

**Importance:**
- Simplifies constraint checking.
- Maintains data consistency.
- Reduces the need for expensive joins during validation.

### 34. List the steps of query processing.

1. Parsing and validation.
2. Translation into an internal representation.
3. Query optimization.
4. Query execution.
5. Returning the result.

### 35. What is query optimization? Why is it needed?

Query optimization is the process of selecting an efficient execution plan for an SQL query.

**Importance:**
- Reduces execution time.
- Minimizes disk I/O.
- Improves memory utilization.
- Reduces unnecessary operations.

### 36. What is a correlated subquery? Give an example.

A correlated subquery is a subquery that refers to columns from the outer query and is logically evaluated for each outer row.

```sql
SELECT e.employee_name, e.salary
FROM Employee e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM Employee e2
    WHERE e2.dept_id = e.dept_id
);
```

This query retrieves employees earning more than the average salary of their own department.

### 37. Differentiate between IN and EXISTS operators.

| IN | EXISTS |
|---|---|
| Checks whether a value matches a value in a set. | Checks whether a subquery returns at least one row. |
| Commonly used for value membership. | Commonly used for existence checks. |
| NULL handling can affect results, especially with NOT IN. | EXISTS depends on whether rows are returned. |

**Example:**
```sql
SELECT * FROM Student
WHERE course_id IN (
    SELECT course_id FROM Course
);
```

```sql
SELECT * FROM Course c
WHERE EXISTS (
    SELECT 1 FROM Student s
    WHERE s.course_id = c.course_id
);
```

### 38. What is a composite index? When is it useful?

A composite index is an index created on two or more columns of a table.

**Example:**
```sql
CREATE INDEX idx_employee_dept_salary
ON Employee(dept_id, salary);
```

It is useful when queries frequently filter or sort using the indexed columns in a suitable order.

The leading-column order is important for B-tree indexes.

### 39. What is a deadlock? State one method to handle it.

A deadlock occurs when two or more transactions wait indefinitely for resources locked by each other.

**Example:**
- Transaction T1 locks Resource A and waits for B.
- Transaction T2 locks Resource B and waits for A.

**Handling methods:**
1. Deadlock detection and transaction rollback.
2. Prevention using a consistent lock ordering.
3. Timeout-based handling.

### 40. Differentiate between a shared lock and an exclusive lock.

| Shared Lock (S) | Exclusive Lock (X) |
|---|---|
| Used for reading data. | Used for modifying data. |
| Multiple transactions can hold shared locks together. | Conflicts with other shared or exclusive locks on the same resource. |
| Does not permit conflicting writes. | Prevents conflicting reads and writes under the lock protocol. |

---

# Section C: 6-Mark Questions (26)

### 1. Explain the components of the ER model with notations. Draw an ER diagram for a Hospital Management System.

**ER Model:**

The Entity Relationship model is used to represent entities, their attributes and relationships in a database.

**Components and Notations:**

| Component | Notation | Meaning |
|---|---|---|
| Entity | Rectangle | Real-world object |
| Weak Entity | Double rectangle | Entity dependent on another entity |
| Attribute | Oval | Property of an entity |
| Key Attribute | Underlined oval | Uniquely identifies an entity |
| Relationship | Diamond | Association between entities |
| Multivalued Attribute | Double oval | Attribute having multiple values |
| Derived Attribute | Dashed oval | Attribute calculated from other attributes |
| Total Participation | Double line | Every entity instance must participate |

**Hospital Management System ER Diagram:**

```mermaid
erDiagram
    PATIENT ||--o{ APPOINTMENT : books
    DOCTOR ||--o{ APPOINTMENT : attends
    DEPARTMENT ||--o{ DOCTOR : employs
    PATIENT ||--o{ BILL : receives
    APPOINTMENT ||--o| PRESCRIPTION : generates

    PATIENT {
        int patient_id PK
        string name
        int age
        string phone
    }

    DOCTOR {
        int doctor_id PK
        string name
        string specialization
    }

    DEPARTMENT {
        int department_id PK
        string department_name
    }

    APPOINTMENT {
        int appointment_id PK
        date appointment_date
        int patient_id FK
        int doctor_id FK
    }

    BILL {
        int bill_id PK
        decimal amount
        int patient_id FK
    }

    PRESCRIPTION {
        int prescription_id PK
        string medicines
        int appointment_id FK
    }
```

**Explanation:**
1. A patient can book multiple appointments.
2. A doctor can attend multiple appointments.
3. A department can employ multiple doctors.
4. A patient can receive multiple bills.
5. An appointment can generate a prescription.

**Conclusion:** ER diagrams help design a database clearly before converting it into relational tables.

### 2. For the schema Employee(emp_id, name, salary, dept_id) and Department(dept_id, dept_name), write SQL queries.

**1. List employees with department names.**

```sql
SELECT
    e.emp_id,
    e.name,
    d.dept_name
FROM Employee e
INNER JOIN Department d
ON e.dept_id = d.dept_id;
```

**2. Find the department-wise average salary.**

```sql
SELECT
    dept_id,
    AVG(salary) AS average_salary
FROM Employee
GROUP BY dept_id;
```

**3. Show departments having more than 5 employees.**

```sql
SELECT
    d.dept_id,
    d.dept_name,
    COUNT(e.emp_id) AS total_employees
FROM Department d
INNER JOIN Employee e
ON d.dept_id = e.dept_id
GROUP BY d.dept_id, d.dept_name
HAVING COUNT(e.emp_id) > 5;
```

**4. Find the second highest distinct salary.**

```sql
SELECT MAX(salary) AS second_highest_salary
FROM Employee
WHERE salary < (
    SELECT MAX(salary)
    FROM Employee
);
```

**5. List departments with no employees.**

```sql
SELECT
    d.dept_id,
    d.dept_name
FROM Department d
LEFT JOIN Employee e
ON d.dept_id = e.dept_id
WHERE e.emp_id IS NULL;
```

**Explanation:** JOIN combines related records, GROUP BY groups rows, HAVING filters grouped results, and subqueries help calculate values such as the second-highest salary.

### 3. Explain the different types of SQL joins and subqueries with examples.

**SQL Joins:**

A JOIN combines records from two or more tables using a related column.

**1. INNER JOIN:** Returns matching rows from both tables.

```sql
SELECT *
FROM Employee e
INNER JOIN Department d
ON e.dept_id = d.dept_id;
```

**2. LEFT JOIN:** Returns all left-table rows and matching right-table rows.

```sql
SELECT *
FROM Employee e
LEFT JOIN Department d
ON e.dept_id = d.dept_id;
```

**3. RIGHT JOIN:** Returns all right-table rows and matching left-table rows.

```sql
SELECT *
FROM Employee e
RIGHT JOIN Department d
ON e.dept_id = d.dept_id;
```

**4. FULL JOIN:** Returns matching and non-matching rows from both tables.

```sql
SELECT *
FROM Employee e
FULL OUTER JOIN Department d
ON e.dept_id = d.dept_id;
```

**5. CROSS JOIN:** Returns the Cartesian product of both tables.

```sql
SELECT *
FROM Employee
CROSS JOIN Department;
```

**6. SELF JOIN:** Joins a table with itself.

```sql
SELECT
    e.name AS employee,
    m.name AS manager
FROM Employee e
LEFT JOIN Employee m
ON e.manager_id = m.emp_id;
```

**Types of Subqueries:**

**1. Non-Correlated Subquery:** Executes independently of the outer query.

```sql
SELECT *
FROM Employee
WHERE salary > (
    SELECT AVG(salary)
    FROM Employee
);
```

**2. Correlated Subquery:** Refers to the outer query.

```sql
SELECT *
FROM Employee e
WHERE salary > (
    SELECT AVG(salary)
    FROM Employee e2
    WHERE e2.dept_id = e.dept_id
);
```

**Difference:**

| Non-Correlated | Correlated |
|---|---|
| Independent of outer query. | Depends on outer query. |
| Can execute independently. | Logically evaluated for outer rows. |
| Example: Overall average salary. | Example: Department-wise average salary. |

### 4. Explain 1NF, 2NF, 3NF and BCNF with a suitable example, showing decomposition at each step.

Normalization organizes database tables to minimize redundancy and anomalies.

**First Normal Form (1NF):**

- Every column contains atomic values.
- No repeating groups or multiple values in one cell.

Example:

| Student_ID | Student_Name | Courses |
|---|---|---|
| 1 | Rahul | DBMS, Java |

This violates 1NF because Courses contains multiple values.

Convert it into:

| Student_ID | Student_Name | Course |
|---|---|---|
| 1 | Rahul | DBMS |
| 1 | Rahul | Java |

**Second Normal Form (2NF):**

- Must satisfy 1NF.
- No partial dependency of non-prime attributes on a candidate key.

Consider:

`Enrollment(Student_ID, Course_ID, Student_Name, Course_Name, Grade)`

Candidate key: `(Student_ID, Course_ID)`

Dependencies:
- Student_ID → Student_Name
- Course_ID → Course_Name
- (Student_ID, Course_ID) → Grade

Decompose into:

1. Student(Student_ID, Student_Name)
2. Course(Course_ID, Course_Name)
3. Enrollment(Student_ID, Course_ID, Grade)

**Third Normal Form (3NF):**

- Must satisfy 2NF.
- No non-prime attribute should be transitively dependent on a candidate key.

Example:

`Student(Student_ID, Student_Name, Dept_ID, Dept_Name)`

Dependencies:
- Student_ID → Student_Name, Dept_ID
- Dept_ID → Dept_Name

Decompose into:

1. Student(Student_ID, Student_Name, Dept_ID)
2. Department(Dept_ID, Dept_Name)

**Boyce-Codd Normal Form (BCNF):**

A relation is in BCNF if every determinant in every non-trivial functional dependency is a super key.

BCNF is stricter than 3NF.

Example:

`R(Student, Course, Instructor)`

Suppose:
- (Student, Course) → Instructor
- Instructor → Course

Instructor is not a super key, so the relation violates BCNF.

Decompose into:

1. Instructor_Course(Instructor, Course)
2. Student_Instructor(Student, Instructor)

**Conclusion:** Normalization reduces duplication and improves database consistency.

### 5. Explain functional dependencies and attribute closure. Find the candidate key of R(A, B, C, D) with FDs A → B, B → C, C → D. Also explain anomalies.

**Functional Dependency:**

A functional dependency X → Y means that X uniquely determines Y.

**Attribute Closure:**

The closure of X, written X+, is the set of all attributes that can be determined by X using functional dependencies.

Given:

R(A, B, C, D)

FDs:
- A → B
- B → C
- C → D

**Find A+:**

Step 1: Start with A.

A+ = {A}

Step 2: Using A → B.

A+ = {A, B}

Step 3: Using B → C.

A+ = {A, B, C}

Step 4: Using C → D.

A+ = {A, B, C, D}

Therefore:

**A+ = {A, B, C, D}**

Since A determines all attributes, A is a candidate key.

No proper subset of A exists, so it is minimal.

**Candidate Key: A**

**Database Anomalies:**

1. **Insertion Anomaly:** Difficulty inserting information without inserting unrelated information.
2. **Deletion Anomaly:** Deleting one record may accidentally remove other useful information.
3. **Update Anomaly:** The same information must be updated in multiple rows, which can cause inconsistency.

Normalization helps eliminate these anomalies.

### 6. Explain ACID properties in detail with a bank money-transfer example.

ACID properties guarantee reliable transaction processing.

Suppose ₹1,000 is transferred from Account A to Account B.

Initial balance:
- Account A = ₹5,000
- Account B = ₹2,000

**1. Atomicity**

Both debit and credit must happen together. If one fails, the entire transaction is rolled back.

**2. Consistency**

The database must satisfy all rules before and after the transaction.

Total balance remains ₹7,000.

**3. Isolation**

Concurrent transactions should not interfere with the money transfer in an incorrect way.

**4. Durability**

After successful COMMIT, the transaction remains saved even after a crash.

**SQL Example:**

```sql
BEGIN;

UPDATE Account
SET balance = balance - 1000
WHERE account_id = 1
AND balance >= 1000;

UPDATE Account
SET balance = balance + 1000
WHERE account_id = 2;

COMMIT;
```

In a real application, the application must verify that the debit affected exactly one row before performing the credit and committing. Otherwise, it should roll back.

**Conclusion:** ACID properties protect database transactions from incomplete operations and inconsistent data.

### 7. Explain the states of a transaction with a state diagram. Describe concurrency problems.

**Transaction States:**

1. **Active:** Transaction is executing.
2. **Partially Committed:** Final statement has executed, but commit is not yet fully durable.
3. **Committed:** Transaction has completed successfully.
4. **Failed:** Transaction cannot continue because of an error.
5. **Aborted:** Transaction has been rolled back.
6. **Terminated:** Transaction has finished and leaves the system.

**Transaction State Diagram:**

```mermaid
flowchart TD
    A[Active] --> B[Partially Committed]
    B --> C[Committed]
    A --> D[Failed]
    B --> D
    D --> E[Aborted]
    E --> F[Terminated]
    E --> A
    C --> F
```

**Concurrency Problems:**

**1. Lost Update:** Two transactions update the same data, and one update overwrites the other.

**2. Dirty Read:** A transaction reads uncommitted data written by another transaction.

**3. Non-Repeatable Read:** A transaction reads the same row twice and gets different values because another transaction committed an update.

**4. Phantom Read:** Repeating a range query returns additional or fewer rows because another transaction inserted or deleted matching records.

**Solutions:**
- Locking mechanisms.
- Appropriate transaction isolation levels.
- MVCC.
- Serializable transactions.

### 8. Explain partitioning with a PostgreSQL declarative partitioning example.

Partitioning divides a large table into smaller physical parts called partitions.

**Types of Partitioning:**

**1. Horizontal Partitioning:** Divides rows into different partitions.

**2. Vertical Partitioning:** Divides columns into separate tables, usually keeping a common key for joining.

**PostgreSQL Partitioning Methods:**

**Range Partitioning:** Divides records according to ranges.

**List Partitioning:** Divides records according to specific values.

**Hash Partitioning:** Uses a hash function to distribute records.

**Range Partitioning Example:**

```sql
CREATE TABLE sales (
    sale_id INT,
    sale_date DATE,
    amount NUMERIC
)
PARTITION BY RANGE (sale_date);

CREATE TABLE sales_2025
PARTITION OF sales
FOR VALUES FROM ('2025-01-01')
TO ('2026-01-01');

CREATE TABLE sales_2026
PARTITION OF sales
FOR VALUES FROM ('2026-01-01')
TO ('2027-01-01');
```

**List Partitioning Example:**

```sql
CREATE TABLE customers (
    customer_id INT,
    region VARCHAR(20)
)
PARTITION BY LIST (region);

CREATE TABLE customers_india
PARTITION OF customers
FOR VALUES IN ('India');

CREATE TABLE customers_usa
PARTITION OF customers
FOR VALUES IN ('USA');
```

**Hash Partitioning Example:**

```sql
CREATE TABLE orders (
    order_id INT,
    customer_id INT
)
PARTITION BY HASH (customer_id);

CREATE TABLE orders_p0
PARTITION OF orders
FOR VALUES WITH (MODULUS 2, REMAINDER 0);

CREATE TABLE orders_p1
PARTITION OF orders
FOR VALUES WITH (MODULUS 2, REMAINDER 1);
```

**Advantages:**
1. Better management of large tables.
2. Partition pruning can improve query performance.
3. Easier archival and removal of old data.
4. Smaller indexes on individual partitions.

### 9. Explain advanced PostgreSQL features: JSONB, arrays, CTEs, window functions and extensions.

PostgreSQL provides several advanced features.

**1. JSONB**

Stores JSON data in a decomposed binary format.

```sql
CREATE TABLE products (
    id INT,
    details JSONB
);

INSERT INTO products VALUES
(1, '{"name":"Laptop","price":50000}');

SELECT details->>'name'
FROM products;
```

**2. Arrays**

PostgreSQL supports arrays as column data types.

```sql
CREATE TABLE Student (
    id INT,
    subjects TEXT[]
);

INSERT INTO Student
VALUES (1, ARRAY['DBMS','Java','C++']);

SELECT subjects[1]
FROM Student;
```

**3. Common Table Expressions (CTE)**

CTEs create temporary named query results using WITH.

```sql
WITH high_salary AS (
    SELECT *
    FROM Employee
    WHERE salary > 30000
)
SELECT *
FROM high_salary;
```

**4. Window Functions**

Window functions perform calculations across related rows without combining them into a single grouped row.

```sql
SELECT
    name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM Employee;
```

**5. Extensions**

Extensions add additional functionality to PostgreSQL.

Example: PostGIS provides geographic and spatial database functionality.

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
```

**Advantages:**
- Flexible data storage.
- Powerful analytical queries.
- Reusable query logic.
- Extensible database functionality.

### 10. Explain microservices architecture with its components. Compare it with monolithic architecture.

Microservices architecture divides a large application into smaller independent services.

Each service performs a specific function and communicates with other services using APIs or messages.

**Components:**

1. **Services:** Independent units performing business functions.
2. **API Gateway:** Routes incoming requests.
3. **Service Registry:** Maintains information about available services.
4. **Message Broker:** Enables asynchronous communication between services.

**Architecture Diagram:**

```mermaid
flowchart TD
    U[Client] --> G[API Gateway]
    G --> A[User Service]
    G --> B[Order Service]
    G --> C[Payment Service]
    A --> R[Service Registry]
    B --> R
    C --> R
    B --> M[Message Broker]
    M --> C
```

**Monolithic vs Microservices:**

| Monolithic | Microservices |
|---|---|
| One deployable application. | Multiple independent services. |
| Usually shares one deployment lifecycle. | Services can be deployed separately. |
| Scaling often affects the whole application. | Individual services can be scaled. |
| Simpler initial deployment. | More distributed-system complexity. |
| Failure may affect the whole application. | Faults can be isolated with proper design. |

**Advantages of Microservices:**
- Independent deployment.
- Independent scaling.
- Technology flexibility.
- Easier ownership of separate business functions.

**Disadvantages:**
- Network communication overhead.
- Distributed data management.
- Monitoring and deployment complexity.

### 11. Explain super key, candidate key, primary key, alternate key, composite key and foreign key using a Student-Course example.

Consider the following tables:

**Student Table**

| Student_ID | Name | Email |
|---|---|---|
| 101 | Rahul | rahul@mail.com |
| 102 | Amit | amit@mail.com |

**Course Table**

| Course_ID | Course_Name |
|---|---|
| C01 | DBMS |
| C02 | Java |

**Enrollment Table**

| Student_ID | Course_ID | Grade |
|---|---|---|
| 101 | C01 | A |
| 101 | C02 | B |
| 102 | C01 | A |

**Keys:**

1. **Super Key:** Any attribute set that uniquely identifies a row. Example: Student_ID or (Student_ID, Name).
2. **Candidate Key:** A minimal super key. Example: Student_ID and Email, assuming both are unique.
3. **Primary Key:** The selected candidate key. Example: Student_ID.
4. **Alternate Key:** A candidate key not selected as the primary key. Example: Email.
5. **Composite Key:** A key containing multiple attributes. Example: (Student_ID, Course_ID) in Enrollment.
6. **Foreign Key:** An attribute referencing a key in another table. Example: Student_ID in Enrollment references Student.

**SQL Example:**

```sql
CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    email VARCHAR(100) UNIQUE
);

CREATE TABLE Course (
    course_id VARCHAR(10) PRIMARY KEY,
    course_name VARCHAR(50)
);

CREATE TABLE Enrollment (
    student_id INT,
    course_id VARCHAR(10),
    grade CHAR(2),
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id)
        REFERENCES Student(student_id),
    FOREIGN KEY (course_id)
        REFERENCES Course(course_id)
);
```

### 12. Draw an ER diagram for a Library Management System including a weak entity and an M:N relationship. Convert it into relational tables.

A Library Management System manages books, members, authors and book issues.

**Entities:**
- Book
- Member
- Author
- Book_Copy (weak entity)
- Loan

**ER Diagram:**

```mermaid
erDiagram
    BOOK ||--|{ BOOK_COPY : contains
    BOOK }o--o{ AUTHOR : written_by
    MEMBER ||--o{ LOAN : borrows
    BOOK_COPY ||--o{ LOAN : appears_in

    BOOK {
        int book_id PK
        string title
        string publisher
    }

    BOOK_COPY {
        int book_id PK,FK
        int copy_no PK
        string status
    }

    AUTHOR {
        int author_id PK
        string author_name
    }

    MEMBER {
        int member_id PK
        string name
        string phone
    }

    LOAN {
        int loan_id PK
        int member_id FK
        int book_id FK
        int copy_no FK
        date issue_date
        date return_date
    }
```

**Weak Entity:** Book_Copy depends on Book for its identification. Its composite primary key is (book_id, copy_no).

**M:N Relationship:** A book can have multiple authors, and an author can write multiple books. This relationship is converted into an intermediate table.

**Relational Tables:**

```sql
CREATE TABLE Book (
    book_id INT PRIMARY KEY,
    title VARCHAR(100),
    publisher VARCHAR(100)
);

CREATE TABLE Author (
    author_id INT PRIMARY KEY,
    author_name VARCHAR(100)
);

CREATE TABLE Book_Author (
    book_id INT,
    author_id INT,
    PRIMARY KEY (book_id, author_id),
    FOREIGN KEY (book_id) REFERENCES Book(book_id),
    FOREIGN KEY (author_id) REFERENCES Author(author_id)
);

CREATE TABLE Member (
    member_id INT PRIMARY KEY,
    name VARCHAR(100),
    phone VARCHAR(15)
);

CREATE TABLE Book_Copy (
    book_id INT,
    copy_no INT,
    status VARCHAR(20),
    PRIMARY KEY (book_id, copy_no),
    FOREIGN KEY (book_id) REFERENCES Book(book_id)
);

CREATE TABLE Loan (
    loan_id INT PRIMARY KEY,
    member_id INT REFERENCES Member(member_id),
    book_id INT,
    copy_no INT,
    issue_date DATE,
    return_date DATE,
    FOREIGN KEY (book_id, copy_no)
        REFERENCES Book_Copy(book_id, copy_no)
);
```

**Conclusion:** The weak entity is identified using its owner's key, while the M:N relationship is represented through a junction table.

### 13. For R(A, B, C, D, E) with FDs A → B, B → C and CD → E, find the candidate key using attribute closure, identify the highest normal form and decompose the relation up to 3NF.

Given:

R(A, B, C, D, E)

Functional Dependencies:
- A → B
- B → C
- CD → E

**Step 1: Find Candidate Key**

Calculate A+:

A+ = {A}

Using A → B:

A+ = {A, B}

Using B → C:

A+ = {A, B, C}

D is not determined by any dependency. Therefore, D must be included in the candidate key.

Calculate (AD)+:

Start:

(AD)+ = {A, D}

Using A → B:

= {A, B, D}

Using B → C:

= {A, B, C, D}

Using CD → E:

= {A, B, C, D, E}

Therefore:

**Candidate Key = AD**

**Step 2: Identify Highest Normal Form**

1. The relation is in 1NF, assuming all values are atomic.
2. A → B is a partial dependency because A is part of the composite key AD.
3. Therefore, it violates 2NF.

Hence, the highest normal form is **1NF**.

**Step 3: Decompose into 2NF**

Remove partial dependencies:

- R1(A, B)
- R2(A, C, D, E)

In R2, C and E are determined through B and CD. The decomposition can be refined further.

**Step 4: Decompose into 3NF**

A suitable decomposition is:

1. R1(A, B)
2. R2(B, C)
3. R3(C, D, E)

Dependencies:
- A → B in R1.
- B → C in R2.
- CD → E in R3.

Each relation is in BCNF under the stated dependencies.

The original key AD can be reconstructed through the decomposed relations, and the dependencies are preserved.

**Final Answer:** Candidate key = AD; highest normal form of original relation = 1NF; the above decomposition achieves BCNF and therefore 3NF.

### 14. Explain lossless-join and dependency-preserving decomposition with suitable examples.

**Lossless-Join Decomposition:**

A decomposition is lossless if joining the decomposed relations gives exactly the original relation.

Example:

Original:

`Employee(Emp_ID, Dept_ID, Dept_Name)`

Decompose into:

- Employee(Emp_ID, Dept_ID)
- Department(Dept_ID, Dept_Name)

If Dept_ID determines Dept_Name, the decomposition is lossless.

**Dependency Preservation:**

A decomposition is dependency-preserving if all original functional dependencies can be checked without joining the decomposed relations.

Example:

R(A, B, C)

FDs:
- A → B
- B → C

Decompose into:
- R1(A, B)
- R2(B, C)

Both dependencies can be checked independently.

**Difference:**

| Lossless Join | Dependency Preservation |
|---|---|
| Preserves original data without spurious tuples. | Preserves original functional dependencies. |
| Concerned with reconstruction. | Concerned with constraint enforcement. |
| Ensures no information is lost. | Avoids joins for dependency checking. |

A good database decomposition should ideally satisfy both properties.

### 15. Explain the steps of query processing with a neat diagram.

Query processing is the process through which a DBMS converts an SQL query into an executable plan and returns the result.

**Steps:**

**1. Parsing and Validation:**
- Checks SQL syntax.
- Checks table and column names.
- Validates permissions and types.

**2. Translation:**
- Converts the SQL query into an internal representation, such as a relational algebra expression.

**3. Query Optimization:**
- Evaluates alternative execution plans.
- Chooses a cost-effective plan.
- Considers indexes, join methods and table statistics.

**4. Query Execution:**
- Executes the selected plan.
- Retrieves the required records.

**5. Result Generation:**
- Returns the output to the user.

**Diagram:**

```mermaid
flowchart TD
    A[SQL Query] --> B[Parser and Validator]
    B --> C[Translation]
    C --> D[Query Optimizer]
    D --> E[Execution Engine]
    E --> F[Database Storage]
    F --> G[Query Result]
```

**Example:**

```sql
SELECT *
FROM Employee
WHERE salary > 30000;
```

The DBMS parses the query, selects an execution plan and retrieves matching employee records.

### 16. For Student(student_id, name, marks, course_id) and Course(course_id, course_name), write SQL queries.

**1. Display each student with the course name.**

```sql
SELECT
    s.student_id,
    s.name,
    c.course_name
FROM Student s
INNER JOIN Course c
ON s.course_id = c.course_id;
```

**2. Find students scoring above the average marks.**

```sql
SELECT *
FROM Student
WHERE marks > (
    SELECT AVG(marks)
    FROM Student
);
```

**3. Find the topper of each course using a correlated subquery.**

```sql
SELECT
    s.student_id,
    s.name,
    s.marks,
    s.course_id
FROM Student s
WHERE s.marks = (
    SELECT MAX(s2.marks)
    FROM Student s2
    WHERE s2.course_id = s.course_id
);
```

This returns all students tied for the highest marks in their course.

**4. Count the students in each course.**

```sql
SELECT
    c.course_id,
    c.course_name,
    COUNT(s.student_id) AS total_students
FROM Course c
LEFT JOIN Student s
ON c.course_id = s.course_id
GROUP BY c.course_id, c.course_name;
```

**5. List courses with no students.**

```sql
SELECT
    c.course_id,
    c.course_name
FROM Course c
LEFT JOIN Student s
ON c.course_id = s.course_id
WHERE s.student_id IS NULL;
```

### 17. Explain indexing in DBMS. Compare B-tree and hash indexes, and state when an index should not be used.

An index is a database structure that improves data retrieval speed by allowing the DBMS to locate rows without scanning the entire table.

**B-tree Index:**

- Stores indexed values in a balanced tree structure.
- Supports equality and range searches.
- Supports sorting and ordered retrieval.
- Commonly used as the default PostgreSQL index type.

**Hash Index:**

- Uses a hash function to map keys to index entries.
- Primarily supports equality comparisons.
- Does not support ordinary range searches or ordered retrieval.

**Comparison:**

| B-tree | Hash |
|---|---|
| Supports equality searches. | Supports equality searches. |
| Supports range searches. | Does not support range searches. |
| Supports ordered retrieval. | Does not provide ordered retrieval. |
| Suitable for many query types. | Suitable for specific equality workloads. |

**PostgreSQL Examples:**

```sql
CREATE INDEX idx_emp_salary
ON Employee(salary);
```

```sql
CREATE INDEX idx_emp_hash
ON Employee USING HASH(emp_id);
```

**When an Index Should Not Be Used:**

1. Very small tables where a sequential scan is cheaper.
2. Columns with very low selectivity.
3. Tables with frequent insert, update and delete operations where index maintenance outweighs the benefit.
4. Columns rarely used in queries.

**Conclusion:** Indexes improve search performance but require additional storage and maintenance.

### 18. Explain lock-based concurrency control, Two-Phase Locking (2PL) and Strict 2PL. How are deadlocks detected and prevented?

Lock-based concurrency control manages simultaneous access to database records.

**Types of Locks:**

1. Shared Lock (S): Allows compatible read operations.
2. Exclusive Lock (X): Used for write operations and prevents conflicting access.

**Two-Phase Locking (2PL):**

2PL has two phases:

**1. Growing Phase:**
- A transaction can acquire locks.
- It cannot release locks.

**2. Shrinking Phase:**
- A transaction can release locks.
- It cannot acquire new locks.

**Diagram:**

```mermaid
flowchart TD
    A[Transaction Starts] --> B[Growing Phase]
    B --> C[Lock Acquisition]
    C --> D[Lock Point]
    D --> E[Shrinking Phase]
    E --> F[Lock Release]
    F --> G[Transaction Ends]
```

**Strict 2PL:**

- Follows the two-phase locking rule.
- Holds exclusive locks until commit or abort.
- Prevents other transactions from reading uncommitted writes.
- Helps avoid cascading rollbacks.

**Deadlock Example:**

- T1 locks A and waits for B.
- T2 locks B and waits for A.

**Deadlock Detection:**

A Wait-for Graph is used:
- Transactions are represented as nodes.
- An edge T1 → T2 means T1 waits for T2.
- A cycle indicates a deadlock.

**Deadlock Prevention:**

1. Maintain a fixed resource locking order.
2. Use wait-die or wound-wait schemes.
3. Use lock timeouts.
4. Abort and restart a selected transaction when deadlock is detected.

### 19. Explain database clustering. Compare active-active and active-passive clusters, and describe failover.

Database clustering is a method of connecting multiple database servers to provide availability, fault tolerance and sometimes increased performance.

**Active-Active Cluster:**

- Multiple nodes actively handle requests.
- Workloads can be distributed across nodes.
- Provides higher capacity.
- Requires careful coordination and consistency management.

**Active-Passive Cluster:**

- One node actively handles database operations.
- Another node remains ready as a standby.
- Standby takes over when the active node fails.
- Often simpler to operate.

**Comparison:**

| Active-Active | Active-Passive |
|---|---|
| Multiple nodes serve traffic. | Usually one node serves traffic. |
| Can distribute workload. | Standby waits for failure or switchover. |
| More coordination required. | Simpler architecture in many deployments. |
| Can improve read or write availability depending on design. | Failover restores service after node failure. |

**Failover:**

Failover is the process of switching database operations to a healthy standby server when the primary server becomes unavailable.

**Example:**

```mermaid
flowchart TD
    A[Application] --> B[Primary Database]
    B --> C[Replication]
    C --> D[Standby Database]
    B --> E{Primary Failure?}
    E -->|Yes| F[Promote Standby]
    F --> A
```

**Advantages:**
1. High availability.
2. Reduced downtime.
3. Better disaster recovery.
4. Improved service continuity.

### 20. Explain sharding strategies (range, hash and directory-based) with their advantages and challenges.

Sharding is the process of distributing a large database across multiple independent database servers.

Each server stores a portion of the data called a shard.

**1. Range-Based Sharding:**

Data is divided according to ranges of a shard key.

Example:
- Shard 1: Customer IDs 1–1000.
- Shard 2: Customer IDs 1001–2000.

**Advantages:**
- Efficient range queries.
- Easy to understand and organize.

**Challenges:**
- Uneven data distribution.
- Hotspots when certain ranges receive more traffic.

**2. Hash-Based Sharding:**

A hash function distributes records across shards.

Example:

`shard_number = hash(customer_id) % number_of_shards`

**Advantages:**
- Generally distributes data more evenly.
- Reduces sequential range hotspots.

**Challenges:**
- Range queries may require accessing multiple shards.
- Changing shard count can require data redistribution.

**3. Directory-Based Sharding:**

A lookup table stores the mapping between keys and shards.

Example:
- Customer 101 → Shard A.
- Customer 202 → Shard B.

**Advantages:**
- Flexible data placement.
- Supports custom distribution rules.

**Challenges:**
- Directory service becomes an important dependency.
- Requires additional lookup and maintenance.

**Comparison:**

| Strategy | Distribution | Main Advantage |
|---|---|---|
| Range | Based on key ranges | Efficient range queries |
| Hash | Based on hash function | More balanced distribution |
| Directory | Based on lookup mapping | Flexible placement |

### 21. Consider an Employees table. Write SQL queries and explain query optimization.

**1. Retrieve employees whose salary is greater than 30,000.**

```sql
SELECT *
FROM Employees
WHERE salary > 30000;
```

**2. Display employees department-wise in descending order of salary.**

```sql
SELECT
    employee_id,
    employee_name,
    department_id,
    salary
FROM Employees
ORDER BY department_id, salary DESC;
```

**3. Explain how query optimization improves execution.**

Query optimization selects an efficient execution plan.

**Methods:**

1. **Indexing:** Create indexes on frequently filtered columns.
2. **Avoid SELECT *:** Retrieve only required columns.
3. **Use Suitable Joins:** Choose appropriate join conditions.
4. **Statistics:** Keep database statistics updated.
5. **Filtering:** Apply selective conditions to reduce rows.
6. **Execution Plan:** Use EXPLAIN ANALYZE to identify expensive operations.

**Example Index:**

```sql
CREATE INDEX idx_employees_salary
ON Employees(salary);
```

**Analyze Query:**

```sql
EXPLAIN ANALYZE
SELECT *
FROM Employees
WHERE salary > 30000;
```

### 22. Explain the different types of constraints supported by PostgreSQL with SQL examples. Also explain their importance.

Constraints are rules applied to database columns or tables to maintain data integrity.

**1. PRIMARY KEY**

Uniquely identifies every row and cannot contain NULL.

```sql
CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    name VARCHAR(50)
);
```

**2. FOREIGN KEY**

Ensures that a referenced value exists in the parent table, subject to the configured referential actions.

```sql
CREATE TABLE Department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50)
);

CREATE TABLE Employee (
    emp_id INT PRIMARY KEY,
    dept_id INT REFERENCES Department(dept_id)
);
```

**3. UNIQUE**

Ensures that values in a column or column combination are unique.

```sql
CREATE TABLE UserAccount (
    user_id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE
);
```

**4. NOT NULL**

Prevents a column from containing NULL values.

```sql
CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL
);
```

**5. CHECK**

Ensures that values satisfy a specified condition.

```sql
CREATE TABLE Employee (
    emp_id INT PRIMARY KEY,
    salary NUMERIC CHECK (salary >= 0)
);
```

**Importance of Constraints:**

1. Prevent invalid data.
2. Maintain entity integrity.
3. Maintain referential integrity.
4. Prevent duplicate values.
5. Improve database consistency.

### 23. Explain SQL isolation levels and state which concurrency problems each level prevents.

Isolation levels control how transactions interact with each other's changes.

**1. Read Uncommitted:**

- The weakest standard isolation level.
- The SQL standard permits dirty reads.
- PostgreSQL treats READ UNCOMMITTED as READ COMMITTED.

**2. Read Committed:**

- Each statement sees data committed before that statement begins.
- Prevents dirty reads.
- Non-repeatable reads and phantoms can occur.

**3. Repeatable Read:**

- Maintains a consistent snapshot for the transaction.
- Prevents dirty reads and non-repeatable reads.
- PostgreSQL's implementation also prevents phantom reads under its MVCC behavior.
- Serialization anomalies can still occur.

**4. Serializable:**

- Provides behavior equivalent to serial execution of transactions.
- Prevents serialization anomalies.
- Transactions may be aborted and need to be retried.

**Comparison:**

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| Read Uncommitted (standard) | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Standard permits; PostgreSQL prevents |
| Serializable | Prevented | Prevented | Prevented |

**Conclusion:** Higher isolation generally provides stronger consistency but can reduce concurrency or require transaction retries.

### 24. Explain database clustering and its working with a real-world example. Describe replication, load balancing and failover.

Database clustering uses multiple database servers to provide reliability and availability.

**Real-World Example:**

An online banking application must remain available even if one database server fails.

It can use:
- Primary database server.
- Standby database server.
- Replication.
- Health monitoring.
- Failover mechanisms.

**Working:**

1. Application sends a request.
2. The primary database processes the transaction.
3. Changes are replicated to standby servers.
4. Monitoring checks server health.
5. If the primary fails, a standby can be promoted.

**Replication:**

Replication copies data changes from one database server to another.

Types:
- Synchronous replication.
- Asynchronous replication.

**Load Balancing:**

Distributes incoming requests across suitable database nodes. Read replicas can be used for read-heavy workloads.

**Failover:**

Switches service to another healthy database server after a failure.

**Diagram:**

```mermaid
flowchart TD
    A[Banking Application] --> B[Load Balancer]
    B --> C[Primary Database]
    C --> D[Standby Database 1]
    C --> E[Standby Database 2]
    C --> F[Replication]
    F --> D
    F --> E
    C --> G[Health Monitoring]
    G --> H{Primary Failed?}
    H -->|Yes| I[Failover]
    I --> D
```

**Advantages:**
1. High availability.
2. Fault tolerance.
3. Improved read scalability.
4. Reduced downtime.

### 25. Write SQL queries to calculate average department salary and retrieve employees above their department average. Explain correlated subqueries.

**1. Calculate the average salary of each department.**

```sql
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM Employees
GROUP BY department_id;
```

**2. Retrieve employees whose salary is greater than their department's average salary.**

```sql
SELECT
    e.employee_id,
    e.employee_name,
    e.department_id,
    e.salary
FROM Employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM Employees e2
    WHERE e2.department_id = e.department_id
);
```

**3. Explain how a correlated subquery works.**

A correlated subquery depends on the outer query.

**Working:**

1. The outer query selects an employee.
2. The inner query finds the average salary for that employee's department.
3. The employee's salary is compared with that average.
4. If the salary is higher, the employee is returned.
5. The process is logically applied to each outer row.

**Example:**

Suppose:

| Employee | Department | Salary |
|---|---|---|
| Rahul | 10 | 50000 |
| Amit | 10 | 30000 |
| Priya | 20 | 40000 |
| Neha | 20 | 20000 |

Department 10 average = 40,000.

Department 20 average = 30,000.

Result:
- Rahul
- Priya

Both employees earn more than their respective department averages.

### 26. What is concurrency control in DBMS? Explain shared locks and exclusive locks with examples. Also describe how locking helps maintain data consistency.

**Concurrency Control:**

Concurrency control is a DBMS technique that manages simultaneous transactions to ensure data consistency and correctness.

It prevents problems such as:
- Lost updates.
- Dirty reads.
- Inconsistent reads.
- Conflicting writes.

**1. Shared Lock (S Lock):**

A shared lock is used when a transaction wants to read data.

Features:
- Multiple transactions can hold compatible shared locks.
- Shared locks prevent conflicting exclusive access under the locking protocol.
- Used for reading operations.

Example:

```sql
BEGIN;

SELECT *
FROM Account
WHERE account_id = 1
FOR SHARE;

COMMIT;
```

**2. Exclusive Lock (X Lock):**

An exclusive lock is used when a transaction wants to modify data.

Features:
- Prevents conflicting shared or exclusive locks.
- Allows safe modification under the locking protocol.
- Only one transaction can hold the conflicting exclusive lock at a time.

Example:

```sql
BEGIN;

SELECT *
FROM Account
WHERE account_id = 1
FOR UPDATE;

UPDATE Account
SET balance = balance - 500
WHERE account_id = 1;

COMMIT;
```

**Lock Compatibility:**

| Lock Requested | Existing Shared | Existing Exclusive |
|---|---|---|
| Shared | Compatible | Not compatible |
| Exclusive | Not compatible | Not compatible |

**How Locking Maintains Consistency:**

1. Prevents simultaneous conflicting updates.
2. Controls access to shared records.
3. Helps prevent lost updates.
4. Maintains transaction isolation.
5. Protects data during critical operations.

**Conclusion:** Lock-based concurrency control ensures that multiple users can access the database safely without causing incorrect updates or inconsistent results.

---

# Important Exam Revision Points

| Topic | Important Concept |
|---|---|
| ER Model | Entity, Attribute, Relationship |
| Normalization | 1NF, 2NF, 3NF, BCNF |
| Keys | Primary, Foreign, Candidate, Super |
| Transactions | ACID Properties |
| SQL | Joins, Subqueries, GROUP BY, HAVING |
| Concurrency | Locks, 2PL, Deadlocks |
| PostgreSQL | JSONB, VACUUM, EXPLAIN ANALYZE |
| Indexing | B-tree, Hash, GIN, GiST |
| Distributed DBMS | Clustering, Sharding, Replication |
| Architecture | Monolithic and Microservices |
| Searching | Linear Search, Binary Search |
| Query Processing | Parsing, Optimization, Execution |

---

# Important SQL Commands for Practical Exams

```sql
-- Create a database
CREATE DATABASE College;

-- Create a table
CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    marks NUMERIC(5,2)
);

-- Insert data
INSERT INTO Student
VALUES (1, 'Rahul', 85);

-- Display records
SELECT * FROM Student;

-- Update records
UPDATE Student
SET marks = 90
WHERE student_id = 1;

-- Delete records
DELETE FROM Student
WHERE student_id = 1;

-- Group records
SELECT AVG(marks)
FROM Student;

-- Create an index
CREATE INDEX idx_student_marks
ON Student(marks);

-- Display query execution plan
EXPLAIN ANALYZE
SELECT *
FROM Student
WHERE marks > 70;
```

---

**End of DBMS Theory Question Bank**

**Total Questions: 66**
- Section B: 40 questions (3 marks each)
- Section C: 26 questions (6 marks each)

