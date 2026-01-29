# Technical Interview - Mock Set 1

## Focus: Java Core & OOP Fundamentals

---

### Q1: Tell me about yourself and your technical background.

**Answer:**
"I'm [Name], a final year B.Tech student in Computer Science. I have strong foundations in Java and Python programming, with hands-on experience in data structures and algorithms. I've completed projects in [mention 1-2 projects]. I'm particularly interested in backend development and have worked with Spring Boot and MySQL. I'm excited about EPAM's focus on digital transformation and would love to contribute to innovative solutions."

---

### Q2: Explain the four pillars of OOP.

**Answer:**
1. **Encapsulation**: Bundling data and methods together, hiding internal details. Example: Private variables with public getters/setters.

2. **Inheritance**: Child class inherits properties from parent class. Enables code reusability. Example: `class Dog extends Animal`

3. **Polymorphism**: Same method behaving differently.
   - Compile-time: Method overloading
   - Runtime: Method overriding

4. **Abstraction**: Hiding complexity, showing only essentials. Achieved via abstract classes and interfaces.

---

### Q3: What is the difference between `==` and `equals()` in Java?

**Answer:**
- `==` compares **references** (memory addresses)
- `equals()` compares **content/values**

```java
String s1 = "Hello";
String s2 = new String("Hello");
s1 == s2      // false (different objects)
s1.equals(s2) // true (same content)
```

---

### Q4: Explain `final`, `finally`, and `finalize`.

**Answer:**
| Keyword | Purpose |
|---------|---------|
| `final` | Variable: constant, Method: can't override, Class: can't extend |
| `finally` | Block that always executes after try-catch |
| `finalize` | Method called by GC before destroying object (deprecated) |

---

### Q5: What is method overloading vs overriding?

**Answer:**

| Aspect | Overloading | Overriding |
|--------|-------------|------------|
| Definition | Same method name, different parameters | Same signature in child class |
| Binding | Compile-time | Runtime |
| Inheritance | Not required | Required |
| Return type | Can differ | Must be same/covariant |

---

### Q6: Why doesn't Java support multiple inheritance?

**Answer:**
Java doesn't support multiple inheritance with classes to avoid the **Diamond Problem** - ambiguity when two parent classes have the same method.

**Solution**: Java uses **interfaces** for multiple inheritance since Java 8 with default methods.

---

### Q7: Explain ArrayList vs LinkedList.

**Answer:**
| Feature | ArrayList | LinkedList |
|---------|-----------|------------|
| Structure | Dynamic array | Doubly linked list |
| Access | O(1) random access | O(n) traversal |
| Insert/Delete | O(n) - shifting | O(1) at known position |
| Memory | Less overhead | More (node pointers) |
| Use case | Frequent reads | Frequent inserts/deletes |

---

### Q8: What is the difference between abstract class and interface?

**Answer:**
| Feature | Abstract Class | Interface (Java 8+) |
|---------|----------------|---------------------|
| Methods | Abstract + concrete | Abstract + default + static |
| Variables | Any type | Only public static final |
| Constructor | Yes | No |
| Inheritance | Single | Multiple |
| Use | IS-A relationship | Capability/contract |

---

### Q9: Write code to reverse a linked list.

**Answer:**
```java
public ListNode reverse(ListNode head) {
    ListNode prev = null;
    ListNode current = head;
    
    while (current != null) {
        ListNode next = current.next;
        current.next = prev;
        prev = current;
        current = next;
    }
    return prev;
}
```
**Complexity**: O(n) time, O(1) space

---

### Q10: Explain exception handling in Java.

**Answer:**
- **try**: Code that might throw exception
- **catch**: Handle specific exceptions
- **finally**: Always executes (cleanup)
- **throw**: Explicitly throw exception
- **throws**: Declare exceptions in method signature

**Types:**
- Checked: Must handle (IOException)
- Unchecked: Runtime exceptions (NullPointerException)

---

### Q11: What is a HashMap and how does it work internally?

**Answer:**
HashMap stores key-value pairs using hashing.

**Internal Working:**
1. Key's `hashCode()` determines bucket index
2. If collision, uses linked list (Java 7) or tree (Java 8+)
3. `equals()` used to find exact key in bucket

**Time Complexity**: O(1) average, O(n) worst case

---

### Q12: Write SQL to find second highest salary.

**Answer:**
```sql
-- Method 1: Subquery
SELECT MAX(salary) FROM employees 
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Method 2: LIMIT OFFSET
SELECT DISTINCT salary FROM employees 
ORDER BY salary DESC LIMIT 1 OFFSET 1;
```

---

### Q13: Explain ACID properties in database.

**Answer:**
- **Atomicity**: All or nothing - transaction completes fully or rolls back
- **Consistency**: Database moves from one valid state to another
- **Isolation**: Concurrent transactions don't interfere
- **Durability**: Committed changes are permanent

---

### Q14: What is the time complexity of QuickSort?

**Answer:**
| Case | Complexity |
|------|------------|
| Best | O(n log n) |
| Average | O(n log n) |
| Worst | O(n²) - already sorted array |

**Space**: O(log n) for recursion stack

---

### Q15: Write code for Binary Search.

**Answer:**
```java
public int binarySearch(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

---

### Q16: Tell me about a challenging project you worked on.

**Answer (STAR Format):**
- **Situation**: Built an e-commerce website for college project
- **Task**: Had to implement payment integration within tight deadline
- **Action**: Researched APIs, used sandbox testing, implemented retry logic
- **Result**: Successfully integrated Razorpay, learned API integration deeply

---

### Q17: Any questions for us?

**Good Questions to Ask:**
1. "What does the training program at EPAM cover?"
2. "What technologies will I work with initially?"
3. "How is the team structure for freshers?"
4. "What growth opportunities exist for new joiners?"

---

*Prepare your project discussions thoroughly!*
