# Experiment 1: Table Creation and Basic SQL Operations

## Aim
To create tables with given constraints, insert data into the tables, and perform basic SQL operations such as CREATE, DELETE, UPDATE, ALTER, and DROP.

---

## Theory

A Database Management System (DBMS) allows users to store, manage, and manipulate data efficiently. One of the fundamental tasks in DBMS is creating tables and performing operations on them.

### 1. Table Creation
A table is a collection of related data organized in rows and columns. Tables are created using the `CREATE TABLE` statement with constraints like:
- Primary Key: Uniquely identifies each record.
- Foreign Key: Links one table to another.
- NOT NULL: Ensures that a column cannot have NULL values.

### 2. Data Manipulation
After creating a table, data can be inserted using `INSERT INTO` statements.

### 3. SQL Operations
- `CREATE`: Used to create tables.
- `INSERT`: Used to add data into tables.
- `DELETE`: Removes records from a table.
- `UPDATE`: Modifies existing data.
- `ALTER`: Changes table structure.
- `DROP`: Deletes the entire table.

These operations are essential for managing relational databases effectively.

---

## Questions

1. Create Employee and Department tables with appropriate constraints.
2. Insert the given records into both tables.
3. Create a new table Employee_Master using data from Employee table.
4. Delete records from Employee_Master where DeptNo is 10.
5. Update salary of employees by 10% for DeptNo 20 in Employee_Master.
6. Modify the salary column size in Employee_Master.
7. Delete the Employee_Master table.

---

## Queries

### 1. Create Employee Table
```sql
CREATE TABLE EMPLOYEE (
    EMPNO NUMBER(4) PRIMARY KEY,
    ENAME VARCHAR2(20) NOT NULL,
    JOB VARCHAR2(20),
    MGR NUMBER(4),
    HIREDATE DATE,
    SAL NUMBER(10),
    COMM NUMBER(7),
    DEPTNO NUMBER(2)
);