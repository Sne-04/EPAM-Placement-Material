# Technical MCQs for EPAM Online Assessment

## Section A: Java Fundamentals

### Core Java

**Q1.** Which of the following is NOT a Java keyword?
- A) static
- B) void
- C) main
- D) public

**Answer:** C) main
> `main` is a method name, not a keyword.

---

**Q2.** What is the default value of an int variable in Java?
- A) null
- B) 0
- C) undefined
- D) -1

**Answer:** B) 0

---

**Q3.** Which keyword is used to prevent inheritance?
- A) static
- B) final
- C) abstract
- D) private

**Answer:** B) final

---

**Q4.** What is the output?
```java
String s1 = "Hello";
String s2 = new String("Hello");
System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```
- A) true, true
- B) false, false
- C) false, true
- D) true, false

**Answer:** C) false, true
> `==` compares references, `equals()` compares content.

---

**Q5.** Which collection allows duplicate elements?
- A) Set
- B) HashSet
- C) ArrayList
- D) TreeSet

**Answer:** C) ArrayList

---

**Q6.** What is the size of int in Java?
- A) 2 bytes
- B) 4 bytes
- C) 8 bytes
- D) Platform dependent

**Answer:** B) 4 bytes

---

**Q7.** Which of the following is true about constructors?
- A) Can be inherited
- B) Can be overloaded
- C) Can be static
- D) Must have return type

**Answer:** B) Can be overloaded

---

**Q8.** What is the output?
```java
int x = 10;
System.out.println(x++ + ++x);
```
- A) 20
- B) 21
- C) 22
- D) 23

**Answer:** C) 22
> 10 + 12 = 22 (x becomes 11, then 12)

---

**Q9.** Which access modifier allows access from same package only?
- A) private
- B) protected
- C) default (no modifier)
- D) public

**Answer:** C) default

---

**Q10.** Which is the correct way to start a thread?
- A) thread.run()
- B) thread.start()
- C) thread.execute()
- D) thread.begin()

**Answer:** B) thread.start()

---

### Object-Oriented Programming

**Q11.** What is Encapsulation?
- A) Wrapping data and methods together
- B) Inheriting properties
- C) Many forms of a method
- D) Hiding implementation

**Answer:** A) Wrapping data and methods together

---

**Q12.** Which concept allows "is-a" relationship?
- A) Encapsulation
- B) Polymorphism
- C) Inheritance
- D) Abstraction

**Answer:** C) Inheritance

---

**Q13.** Method overloading is an example of:
- A) Runtime polymorphism
- B) Compile-time polymorphism
- C) Abstraction
- D) Encapsulation

**Answer:** B) Compile-time polymorphism

---

**Q14.** What is the output?
```java
class Parent {
    void show() { System.out.println("Parent"); }
}
class Child extends Parent {
    void show() { System.out.println("Child"); }
}
Parent p = new Child();
p.show();
```
- A) Parent
- B) Child
- C) Compilation Error
- D) Runtime Error

**Answer:** B) Child (Runtime Polymorphism)

---

**Q15.** A class can implement:
- A) Only one interface
- B) Multiple interfaces
- C) Only abstract classes
- D) None

**Answer:** B) Multiple interfaces

---

**Q16.** Abstract class vs Interface (Java 8+):
- A) Interface cannot have method body
- B) Abstract class can have constructors
- C) Interface can have default methods
- D) Both B and C

**Answer:** D) Both B and C

---

**Q17.** Which is NOT a pillar of OOP?
- A) Encapsulation
- B) Compilation
- C) Inheritance
- D) Polymorphism

**Answer:** B) Compilation

---

**Q18.** What happens if we don't override abstract method?
- A) Compilation error
- B) Runtime error
- C) Method is ignored
- D) Default implementation used

**Answer:** A) Compilation error

---

### Exception Handling

**Q19.** Which is checked exception?
- A) NullPointerException
- B) ArrayIndexOutOfBoundsException
- C) IOException
- D) ArithmeticException

**Answer:** C) IOException

---

**Q20.** What is the output?
```java
try {
    int a = 10/0;
} catch(Exception e) {
    System.out.println("Exception");
} finally {
    System.out.println("Finally");
}
```
- A) Exception
- B) Finally
- C) Exception Finally
- D) Compilation Error

**Answer:** C) Exception Finally

---

**Q21.** Difference between throw and throws:
- A) throw is used in method signature
- B) throws is used to throw exception
- C) throw is used to throw exception
- D) No difference

**Answer:** C) throw is used to throw exception

---

### Collections Framework

**Q22.** HashMap vs Hashtable:
- A) HashMap is synchronized
- B) Hashtable allows null keys
- C) HashMap allows null keys
- D) Both are same

**Answer:** C) HashMap allows null keys

---

**Q23.** ArrayList vs LinkedList:
- A) ArrayList is faster for insertion
- B) LinkedList is faster for random access
- C) ArrayList is faster for random access
- D) Both are same

**Answer:** C) ArrayList is faster for random access

---

**Q24.** Which maintains insertion order?
- A) HashSet
- B) TreeSet
- C) LinkedHashSet
- D) HashMap

**Answer:** C) LinkedHashSet

---

**Q25.** Iterator vs ListIterator:
- A) Iterator can traverse backwards
- B) ListIterator is for all collections
- C) ListIterator can traverse both directions
- D) Both are same

**Answer:** C) ListIterator can traverse both directions

---

## Section B: Python Fundamentals

**Q26.** Which is NOT a valid Python data type?
- A) List
- B) Tuple
- C) Array
- D) Dictionary

**Answer:** C) Array (need to import)

---

**Q27.** What is the output?
```python
print(type([]))
```
- A) <class 'tuple'>
- B) <class 'list'>
- C) <class 'array'>
- D) <class 'set'>

**Answer:** B) <class 'list'>

---

**Q28.** Which is mutable in Python?
- A) String
- B) Tuple
- C) List
- D) Integer

**Answer:** C) List

---

**Q29.** What is the output?
```python
x = [1, 2, 3]
print(x[-1])
```
- A) 1
- B) 2
- C) 3
- D) Error

**Answer:** C) 3

---

**Q30.** What does `//` operator do in Python?
- A) Division
- B) Modulus
- C) Floor division
- D) Power

**Answer:** C) Floor division

---

**Q31.** What is the output?
```python
print("Hello" * 2)
```
- A) Hello2
- B) HelloHello
- C) Error
- D) Hello Hello

**Answer:** B) HelloHello

---

**Q32.** Which keyword is used for function in Python?
- A) function
- B) def
- C) func
- D) define

**Answer:** B) def

---

**Q33.** What is `__init__` in Python?
- A) Destructor
- B) Constructor
- C) Static method
- D) Class method

**Answer:** B) Constructor

---

**Q34.** What is the output?
```python
x = {1, 2, 3, 2, 1}
print(len(x))
```
- A) 5
- B) 3
- C) 2
- D) Error

**Answer:** B) 3 (Set removes duplicates)

---

**Q35.** Which is used for exception handling in Python?
- A) try-except
- B) try-catch
- C) try-handle
- D) try-error

**Answer:** A) try-except

---

## Section C: DBMS & SQL

**Q36.** What is a Primary Key?
- A) Can have NULL values
- B) Uniquely identifies each row
- C) Can have duplicates
- D) Is optional

**Answer:** B) Uniquely identifies each row

---

**Q37.** Which SQL command is used to retrieve data?
- A) INSERT
- B) UPDATE
- C) SELECT
- D) DELETE

**Answer:** C) SELECT

---

**Q38.** What does ACID stand for in database?
- A) Atomicity, Consistency, Isolation, Durability
- B) Atomicity, Concurrency, Isolation, Durability
- C) Automation, Consistency, Isolation, Duration
- D) None of these

**Answer:** A) Atomicity, Consistency, Isolation, Durability

---

**Q39.** Which join returns all rows from left table?
- A) INNER JOIN
- B) RIGHT JOIN
- C) LEFT JOIN
- D) CROSS JOIN

**Answer:** C) LEFT JOIN

---

**Q40.** What is output of:
```sql
SELECT COUNT(*) FROM employees WHERE salary > 50000;
```
- A) Returns all employees
- B) Returns count of employees with salary > 50000
- C) Error
- D) Returns maximum salary

**Answer:** B) Returns count of employees with salary > 50000

---

**Q41.** Which normal form removes partial dependency?
- A) 1NF
- B) 2NF
- C) 3NF
- D) BCNF

**Answer:** B) 2NF

---

**Q42.** What is a Foreign Key?
- A) Primary key of same table
- B) Reference to primary key of another table
- C) Unique key
- D) Candidate key

**Answer:** B) Reference to primary key of another table

---

**Q43.** Which clause is used for filtering groups?
- A) WHERE
- B) HAVING
- C) GROUP BY
- D) ORDER BY

**Answer:** B) HAVING

---

**Q44.** DELETE vs TRUNCATE:
- A) DELETE can be rolled back
- B) TRUNCATE can be rolled back
- C) Both are same
- D) DELETE is faster

**Answer:** A) DELETE can be rolled back

---

**Q45.** What is the correct order of SQL clauses?
- A) SELECT, FROM, WHERE, GROUP BY, HAVING, ORDER BY
- B) SELECT, WHERE, FROM, GROUP BY, ORDER BY, HAVING
- C) FROM, SELECT, WHERE, GROUP BY, HAVING, ORDER BY
- D) SELECT, FROM, GROUP BY, WHERE, HAVING, ORDER BY

**Answer:** A) SELECT, FROM, WHERE, GROUP BY, HAVING, ORDER BY

---

## Section D: Data Structures

**Q46.** What is the time complexity of binary search?
- A) O(n)
- B) O(n²)
- C) O(log n)
- D) O(1)

**Answer:** C) O(log n)

---

**Q47.** Which data structure uses FIFO?
- A) Stack
- B) Queue
- C) Tree
- D) Graph

**Answer:** B) Queue

---

**Q48.** Stack operations are called:
- A) Enqueue, Dequeue
- B) Push, Pop
- C) Insert, Delete
- D) Add, Remove

**Answer:** B) Push, Pop

---

**Q49.** What is the worst case time complexity of Quick Sort?
- A) O(n log n)
- B) O(n)
- C) O(n²)
- D) O(log n)

**Answer:** C) O(n²)

---

**Q50.** Which traversal visits Root, Left, Right?
- A) Inorder
- B) Preorder
- C) Postorder
- D) Level order

**Answer:** B) Preorder

---

**Q51.** Height of a complete binary tree with n nodes is:
- A) O(n)
- B) O(log n)
- C) O(n²)
- D) O(1)

**Answer:** B) O(log n)

---

**Q52.** Which is NOT a linear data structure?
- A) Array
- B) Stack
- C) Tree
- D) Queue

**Answer:** C) Tree

---

**Q53.** Linked List vs Array:
- A) Linked List has faster random access
- B) Array allows dynamic size
- C) Linked List has better insertion
- D) Array uses less memory

**Answer:** C) Linked List has better insertion

---

**Q54.** What is the space complexity of merge sort?
- A) O(1)
- B) O(n)
- C) O(log n)
- D) O(n²)

**Answer:** B) O(n)

---

**Q55.** Hash table average case search complexity:
- A) O(n)
- B) O(1)
- C) O(log n)
- D) O(n²)

**Answer:** B) O(1)

---

## Section E: Pseudocode

**Q56.** What does this code do?
```
function mystery(arr[], n):
    for i = 0 to n-1:
        for j = 0 to n-i-2:
            if arr[j] > arr[j+1]:
                swap(arr[j], arr[j+1])
```
- A) Binary Search
- B) Bubble Sort
- C) Selection Sort
- D) Insertion Sort

**Answer:** B) Bubble Sort

---

**Q57.** What is the output?
```
x = 5
while x > 0:
    print(x)
    x = x - 1
```
- A) 5 4 3 2 1
- B) 1 2 3 4 5
- C) 5 4 3 2 1 0
- D) Infinite loop

**Answer:** A) 5 4 3 2 1

---

**Q58.** What is returned?
```
function calc(n):
    if n <= 1:
        return n
    return calc(n-1) + calc(n-2)

print(calc(6))
```
- A) 6
- B) 8
- C) 13
- D) 21

**Answer:** B) 8 (Fibonacci: 0,1,1,2,3,5,8)

---

**Q59.** What is the time complexity?
```
for i = 1 to n:
    for j = 1 to n:
        print(i, j)
```
- A) O(n)
- B) O(n²)
- C) O(log n)
- D) O(n log n)

**Answer:** B) O(n²)

---

**Q60.** What does this return?
```
function f(a, b):
    if b == 0:
        return a
    return f(b, a % b)

print(f(48, 18))
```
- A) 48
- B) 18
- C) 6
- D) 0

**Answer:** C) 6 (GCD using Euclidean algorithm)

---

## Quick Answer Key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|-----|---|-----|---|-----|---|-----|
| 1 | C | 16 | D | 31 | B | 46 | C |
| 2 | B | 17 | B | 32 | B | 47 | B |
| 3 | B | 18 | A | 33 | B | 48 | B |
| 4 | C | 19 | C | 34 | B | 49 | C |
| 5 | C | 20 | C | 35 | A | 50 | B |
| 6 | B | 21 | C | 36 | B | 51 | B |
| 7 | B | 22 | C | 37 | C | 52 | C |
| 8 | C | 23 | C | 38 | A | 53 | C |
| 9 | C | 24 | C | 39 | C | 54 | B |
| 10 | B | 25 | C | 40 | B | 55 | B |
| 11 | A | 26 | C | 41 | B | 56 | B |
| 12 | C | 27 | B | 42 | B | 57 | A |
| 13 | B | 28 | C | 43 | B | 58 | B |
| 14 | B | 29 | C | 44 | A | 59 | B |
| 15 | B | 30 | C | 45 | A | 60 | C |

---

*Master these concepts - they appear frequently in EPAM assessments!*
