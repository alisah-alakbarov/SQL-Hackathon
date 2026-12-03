# 🏆 SQL Hackathon 2 — Round 2

> **1 question = 5 points | MAX_TOTAL_ROUND_2 : 30 PTS**

All tasks and SQL solutions from Round 2 of SQL Hackathon 2. All queries are written on the **Oracle HR** schema.

---

## 📋 Tasks

### TASK 1 — Even Numbers Divisible by 6

**Condition:** Find numbers from 1 to 100,000 that are divisible by 6 and are even numbers.

```sql
SELECT LEVEL * 6 AS even_number
FROM   DUAL
CONNECT BY LEVEL <= 100000 / 6;
```

---

### TASK 2 — Remove Duplicate Rows

**Condition:** The Duplex table contains duplicate rows. Delete the duplicates (keep only two rows).

```sql
DELETE FROM duplex a
WHERE  ROWID > (
    SELECT MIN(ROWID)
    FROM   duplex b
    WHERE  a.first_name = b.first_name
      AND  a.lastname   = b.last_name
      AND  a.salary     = b.salary
);
```

---

### TASK 3 — Employee Count and Percentage by Department

**Condition:** Show total employee count per DEP_ID and what percentage that department makes up of the whole company. Order by DEP_ID and percentage.

```sql
SELECT   department_id,
         COUNT(*) AS emp_count,
         ROUND(
             COUNT(*) / (SELECT COUNT(*) FROM HR.EMPLOYEES) * 100,
         2) AS percentage
FROM     HR.EMPLOYEES
GROUP BY department_id
ORDER BY department_id, percentage;
```

---

### TASK 4 — Employees with Two 'a' Letters

**Condition:** Find employees whose name contains exactly two 'a' letters (case insensitive) and whose commission_pct is not in: 0.1, 0.11, 0.12, 0.15, null.

```sql
SELECT first_name,
       commission_pct
FROM   HR.EMPLOYEES
WHERE  LENGTH(first_name) - LENGTH(REPLACE(LOWER(first_name), 'a', '')) = 2
  AND  commission_pct NOT IN (0.1, 0.11, 0.12, 0.15)
  AND  commission_pct IS NOT NULL;
```

---

### TASK 5 — Employee List by Department (LISTAGG)

**Condition:** Show all employees in each department in a single column.

**Expected output:**

| DEP_ID | EMP_LIST |
|--------|----------|
| 90 | King Steven; Kochhar Neena; De Haan Lex; |
| ... | ... |

```sql
SELECT   dep.department_id,
         LISTAGG(emp.last_name || ' ' || emp.first_name, '; ')
             WITHIN GROUP (ORDER BY emp.last_name) AS EMP_LIST
FROM     HR.EMPLOYEES emp
LEFT JOIN HR.DEPARTMENTS dep
       ON dep.department_id = emp.department_id
GROUP BY dep.department_id;
```

---

### TASK 6 — DDL: MAGAZINE & MALLAR Structure

**Condition:** MAGAZINE and MALLAR tables exist. Each MAGAZINE can have many products, and each product can be in multiple stores. Create a structure to reflect these relationships.

**Table structures:**

| MAGAZINE | | MALLAR | |
|----------|-|--------|-|
| id | int | id | int |
| ename | string | tname | string |
| unvan | string | qiymet | number |

> **Many-to-Many** relationship — requires a junction table MAGAZINE_MALLAR.

```sql
CREATE TABLE MAGAZINE (
    id_    INT PRIMARY KEY,
    ename  VARCHAR2(100),
    unvan  VARCHAR2(200)
);

CREATE TABLE MALLAR (
    id_     INT PRIMARY KEY,
    tname   VARCHAR2(100),
    qiymet  NUMBER(10, 2)
);

CREATE TABLE MAGAZINE_MALLAR (
    magazine_id INT,
    mall_id     INT,
    PRIMARY KEY (magazine_id, mall_id),
    FOREIGN KEY (magazine_id) REFERENCES MAGAZINE(id_),
    FOREIGN KEY (mall_id)     REFERENCES MALLAR(id_)
);
```

---

## 🛠 SQL Concepts Used

| Concept | Tasks |
|---------|-------|
| `CONNECT BY LEVEL` (hierarchical) | TASK 1 |
| `DELETE` + `ROWID` (duplicate removal) | TASK 2 |
| `COUNT` + subquery + percentage | TASK 3 |
| `REPLACE` + `LENGTH` (letter count) | TASK 4 |
| `LISTAGG` + `WITHIN GROUP` | TASK 5 |
| `DDL` — `CREATE TABLE` + `FOREIGN KEY` (Many-to-Many) | TASK 6 |

---

*SQL Hackathon 2 · Round 2 — Oracle HR Schema*
