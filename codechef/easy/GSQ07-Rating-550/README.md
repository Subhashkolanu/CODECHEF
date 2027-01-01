# GSQ07 - Rating 550

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

### How to insert to a table

Listen

Write a query to add the below mentioned employee details to the 'employee' table.

```
  Employee_id - 6, 
  Employee_Name - 'Brandon Kim', 
  Department - 'Operations'

```

Refer to the **employee** table created in the previous problem.

```
┌─────────────┬────────────────┬────────────┐
│ Employee_id │ Employee_Name │ Department │
├─────────────┼────────────────┼────────────┤
│ 1 │ Kayla Thompson │ Sales │
│ 2 │ Ethan Chen │ Operations │
│ 3 │ Julia Lee │ Hr │
│ 4 │ Marcus Garcia │ Product │
│ 5 │ Samantha Park │ Operations │
└─────────────┴────────────────┴────────────┘

```

## Solution

**Language:** SQL  
**Runtime:** 0.00 s  
**Memory:** N/A  
**Submitted:** 2027-01-01T16:11:47.727Z  

```sql
/* Write a query to add the below mentioned employee details to the EMPLOYEE table.
Employee id: 06, Employee Name: Brandon Kim, Department: Operations
*/

insert into employee(Employee_id,Employee_name,Department)
values(6,'Brandon Kim','Operations');
```

---

[View on CodeChef](https://www.codechef.com/problems/GSQ07)