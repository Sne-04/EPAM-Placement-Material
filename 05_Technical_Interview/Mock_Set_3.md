# Technical Interview - Mock Set 3

## Focus: DBMS, SQL & Python

---

### Q1: What are different types of SQL commands?

**Answer:**
| Type | Commands | Purpose |
|------|----------|---------|
| DDL | CREATE, ALTER, DROP, TRUNCATE | Define structure |
| DML | INSERT, UPDATE, DELETE | Manipulate data |
| DQL | SELECT | Query data |
| DCL | GRANT, REVOKE | Access control |
| TCL | COMMIT, ROLLBACK, SAVEPOINT | Transaction control |

---

### Q2: Explain different types of JOINs.

**Answer:**
```sql
-- INNER JOIN: Matching rows only
SELECT * FROM A INNER JOIN B ON A.id = B.id;

-- LEFT JOIN: All from left + matching from right
SELECT * FROM A LEFT JOIN B ON A.id = B.id;

-- RIGHT JOIN: All from right + matching from left
SELECT * FROM A RIGHT JOIN B ON A.id = B.id;

-- FULL OUTER JOIN: All rows from both
SELECT * FROM A FULL OUTER JOIN B ON A.id = B.id;
```

---

### Q3: What is Normalization? Explain normal forms.

**Answer:**
Normalization reduces data redundancy.

| Form | Rule |
|------|------|
| 1NF | Atomic values, no repeating groups |
| 2NF | 1NF + No partial dependency |
| 3NF | 2NF + No transitive dependency |
| BCNF | 3NF + Every determinant is a candidate key |

---

### Q4: Write SQL to find duplicate records.

**Answer:**
```sql
SELECT name, COUNT(*) as count
FROM employees
GROUP BY name
HAVING COUNT(*) > 1;
```

---

### Q5: Explain indexing in databases.

**Answer:**
Index is a data structure for faster data retrieval.

**Types:**
- Primary/Clustered: Physical order
- Secondary: Separate index structure
- Unique: No duplicates
- Composite: Multiple columns

**Trade-offs:**
- Faster reads, slower writes
- Additional storage space

---

### Q6: What is a view in SQL?

**Answer:**
Virtual table based on SELECT statement.

```sql
CREATE VIEW high_salary AS
SELECT name, salary FROM employees WHERE salary > 50000;

SELECT * FROM high_salary;
```

**Benefits:** Security, simplicity, consistency

---

### Q7: Explain transaction isolation levels.

**Answer:**
| Level | Dirty Read | Non-Repeatable | Phantom |
|-------|------------|----------------|---------|
| Read Uncommitted | Yes | Yes | Yes |
| Read Committed | No | Yes | Yes |
| Repeatable Read | No | No | Yes |
| Serializable | No | No | No |

---

### Q8: What are Python's key features?

**Answer:**
- Interpreted, dynamically typed
- Object-oriented and functional
- Extensive standard library
- Indentation-based syntax
- Memory management (garbage collection)
- Cross-platform

---

### Q9: Explain list vs tuple vs set in Python.

**Answer:**
| Feature | List | Tuple | Set |
|---------|------|-------|-----|
| Mutable | Yes | No | Yes |
| Ordered | Yes | Yes | No |
| Duplicates | Yes | Yes | No |
| Syntax | [1,2,3] | (1,2,3) | {1,2,3} |
| Use case | General | Fixed data | Unique items |

---

### Q10: What is `*args` and `**kwargs`?

**Answer:**
```python
def func(*args, **kwargs):
    print(args)    # Tuple of positional args
    print(kwargs)  # Dict of keyword args

func(1, 2, name="John", age=25)
# Output: (1, 2)
#         {'name': 'John', 'age': 25}
```

---

### Q11: Explain decorators in Python.

**Answer:**
Decorators modify function behavior.

```python
def timer(func):
    def wrapper(*args):
        import time
        start = time.time()
        result = func(*args)
        print(f"Time: {time.time() - start}")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)
```

---

### Q12: What is the difference between shallow and deep copy?

**Answer:**
```python
import copy

original = [[1, 2], [3, 4]]
shallow = copy.copy(original)    # New outer, same inner
deep = copy.deepcopy(original)   # All new objects

original[0][0] = 99
print(shallow[0][0])  # 99 (affected)
print(deep[0][0])     # 1 (not affected)
```

---

### Q13: What is a generator in Python?

**Answer:**
Generator yields values one at a time, saving memory.

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

for num in countdown(5):
    print(num)  # 5, 4, 3, 2, 1
```

---

### Q14: Explain Python's GIL.

**Answer:**
**Global Interpreter Lock (GIL)** allows only one thread to execute Python bytecode at a time.

**Impact:** Limits true parallelism in CPU-bound tasks
**Solution:** Use multiprocessing for CPU-bound tasks

---

### Q15: Write Python code to remove duplicates from list.

**Answer:**
```python
# Method 1: Using set (loses order)
unique = list(set(my_list))

# Method 2: Preserve order
def remove_duplicates(lst):
    seen = set()
    return [x for x in lst if not (x in seen or seen.add(x))]

# Method 3: dict.fromkeys()
unique = list(dict.fromkeys(my_list))
```

---

*Practice SQL queries and Python coding daily!*
