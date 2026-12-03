# 🏆 SQL Hackathon 2 — Round 1

> **1 question = 5 points | MAX_TOTAL_ROUND_1 : 30 PTS**

All tasks and SQL solutions from Round 1 of SQL Hackathon 2. All queries are written on the **Oracle HR** schema.

---

## 📋 Tasks

### TASK 1 — Average Salary by Department

**Condition:** Show departments and their Average Salary — only for departments that have **more than 3** employees.

**Expected output:**

| DEP_ID | DEP_AVG_SAL |
|--------|-------------|
| ...    | ...         |

```sql
SELECT   DEPARTMENT_ID,
         AVG(SALARY) AS DEP_AVG_SAL,
         COUNT(*)
FROM     HR.EMPLOYEES
GROUP BY DEPARTMENT_ID
HAVING   COUNT(*) > 3;
```

---

### TASK 2 — Hire Date by Year-Month

**Condition:** Show year-month and how many employees were hired in that period.

**Expected output:**

| YEAR-MONTH | COUNT |
|------------|-------|
| 1981-02    | 2     |
| 1981-04    | 1     |
| 1981-05    | 1     |

```sql
SELECT   EXTRACT(YEAR  FROM HIRE_DATE) || '-' ||
         LPAD(EXTRACT(MONTH FROM HIRE_DATE), 2, '0') AS "YEAR-MONTH",
         COUNT(*) AS EMP_COUNT
FROM     HR.EMPLOYEES
GROUP BY EXTRACT(YEAR  FROM HIRE_DATE),
         EXTRACT(MONTH FROM HIRE_DATE)
ORDER BY 1;
```

---

### TASK 3 — Name Concatenation

**Condition:** Combine the first 2 letters of the employee's first name and the last 3 letters of their last name (separated by '-').  
**(!)** Only employees whose first name contains lowercase 'a' or 'e'.

**Expected output:**

| # | Result  |
|---|---------|
| 1 | Su-nde  |
| 2 | Da-tin  |
| 3 | He-aer  |
| 4 | El-tes  |
| 5 | Sa-ell  |
| 6 | Da-ein  |
| 7 | La-sot  |
| 8 | Ha-oom  |
| 9 | Ge-ult  |
|10 | Na-ult  |
|11 | Ka-res  |

```sql
SELECT SUBSTR(first_name, 1, 2) || '-' || SUBSTR(last_name, -3) AS Result
FROM   HR.EMPLOYEES
WHERE  LOWER(first_name) LIKE '%a%'
  OR   LOWER(first_name) LIKE '%e%';
```

---

### TASK 4 — Name Length Comparison

**Condition:** If the length of the employee's first name equals the length of their last name, write "Same", otherwise write "Not same".

**Expected output:**

| CNAME    | SERNAME  | YY       |
|----------|----------|----------|
| Bruce    | Ernst    | Same     |
| Daniel   | Faviet   | Same     |
| Hermann  | Baer     | Not same |
| John     | Chen     | Same     |

```sql
SELECT first_name AS CNAME,
       last_name  AS SERNAME,
       CASE
           WHEN LENGTH(first_name) = LENGTH(last_name) THEN 'Same'
           ELSE 'Not same'
       END AS YY
FROM   HR.EMPLOYEES;
```

---

### TASK 5 — Names Starting with '%'

**Condition:** Find employees whose name starts with '%' and contains two '%' characters (excluding the first one).

```sql
SELECT *
FROM   HR.EMPLOYEES
WHERE  FIRST_NAME LIKE '\%%' ESCAPE '\'
  AND  ( LENGTH(FIRST_NAME)
         - LENGTH(REPLACE(FIRST_NAME, '%', '')) ) = 2;
```

---

### TASK 6 — Employee & Manager (LEFT JOIN)

**Condition:** Show employee and their manager information: First name, Last name, Salary for both. Also show employees with no manager.

```sql
SELECT emp.FIRST_NAME  AS EMP_FIRST,
       emp.LAST_NAME   AS EMP_LAST,
       emp.SALARY      AS EMP_SALARY,
       man.FIRST_NAME  AS MAN_FIRST,
       man.LAST_NAME   AS MAN_LAST,
       man.SALARY      AS MAN_SALARY
FROM   HR.EMPLOYEES emp
LEFT JOIN HR.EMPLOYEES man
       ON emp.MANAGER_ID = man.EMPLOYEE_ID;
```

---

## 🛠 SQL Concepts Used

| Concept | Tasks |
|---------|-------|
| `GROUP BY` + `HAVING` | TASK 1 |
| `EXTRACT` + DATE functions | TASK 2 |
| `SUBSTR` + String concatenation | TASK 3 |
| `CASE WHEN` | TASK 4 |
| `LIKE` + `ESCAPE` + `REPLACE` | TASK 5 |
| `LEFT JOIN` (self-join) | TASK 6 |

---

*SQL Hackathon 2 · Round 1 — Oracle HR Schema*
