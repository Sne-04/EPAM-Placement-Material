# Coding Questions for EPAM Online Assessment

## Overview
EPAM typically asks 2-3 coding questions. Solutions in **Java** and **Python**.

---

## Easy Level

### Problem 1: Two Sum
**Problem:** Find two numbers that add up to target, return their indices.

```java
// Java
public int[] twoSum(int[] nums, int target) {
    HashMap<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement)) {
            return new int[] {map.get(complement), i};
        }
        map.put(nums[i], i);
    }
    return new int[] {};
}
```

```python
# Python
def two_sum(nums, target):
    num_map = {}
    for i, num in enumerate(nums):
        if target - num in num_map:
            return [num_map[target - num], i]
        num_map[num] = i
    return []
```
**Complexity:** O(n) time, O(n) space

---

### Problem 2: Reverse String
```java
public String reverse(String s) {
    return new StringBuilder(s).reverse().toString();
}
```
```python
def reverse(s):
    return s[::-1]
```

---

### Problem 3: Palindrome Check
```java
public boolean isPalindrome(String s) {
    s = s.toLowerCase().replaceAll("[^a-z0-9]", "");
    return s.equals(new StringBuilder(s).reverse().toString());
}
```
```python
def is_palindrome(s):
    s = ''.join(c.lower() for c in s if c.isalnum())
    return s == s[::-1]
```

---

### Problem 4: FizzBuzz
```python
def fizzbuzz(n):
    for i in range(1, n+1):
        if i % 15 == 0: print("FizzBuzz")
        elif i % 3 == 0: print("Fizz")
        elif i % 5 == 0: print("Buzz")
        else: print(i)
```

---

## Medium Level

### Problem 5: Valid Parentheses
```java
public boolean isValid(String s) {
    Stack<Character> stack = new Stack<>();
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '{' || c == '[') stack.push(c);
        else {
            if (stack.isEmpty()) return false;
            char top = stack.pop();
            if ((c == ')' && top != '(') || (c == '}' && top != '{') || (c == ']' && top != '['))
                return false;
        }
    }
    return stack.isEmpty();
}
```

---

### Problem 6: Maximum Subarray (Kadane's)
```java
public int maxSubArray(int[] nums) {
    int maxSum = nums[0], currentSum = nums[0];
    for (int i = 1; i < nums.length; i++) {
        currentSum = Math.max(nums[i], currentSum + nums[i]);
        maxSum = Math.max(maxSum, currentSum);
    }
    return maxSum;
}
```
```python
def max_subarray(nums):
    max_sum = current = nums[0]
    for num in nums[1:]:
        current = max(num, current + num)
        max_sum = max(max_sum, current)
    return max_sum
```

---

### Problem 7: Binary Search
```java
public int binarySearch(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

---

### Problem 8: Find Missing Number
```python
def find_missing(nums):
    n = len(nums)
    return n * (n + 1) // 2 - sum(nums)
```

---

### Problem 9: Merge Sorted Arrays
```java
public int[] merge(int[] a, int[] b) {
    int[] result = new int[a.length + b.length];
    int i = 0, j = 0, k = 0;
    while (i < a.length && j < b.length)
        result[k++] = a[i] <= b[j] ? a[i++] : b[j++];
    while (i < a.length) result[k++] = a[i++];
    while (j < b.length) result[k++] = b[j++];
    return result;
}
```

---

### Problem 10: Linked List Cycle
```python
def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
        if slow == fast: return True
    return False
```

---

## Hard Level

### Problem 11: Longest Palindromic Substring
```python
def longest_palindrome(s):
    def expand(l, r):
        while l >= 0 and r < len(s) and s[l] == s[r]:
            l -= 1; r += 1
        return s[l+1:r]
    
    result = ""
    for i in range(len(s)):
        for p in [expand(i, i), expand(i, i+1)]:
            if len(p) > len(result): result = p
    return result
```

---

### Problem 12: LRU Cache
```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = OrderedDict()
    
    def get(self, key):
        if key not in self.cache: return -1
        self.cache.move_to_end(key)
        return self.cache[key]
    
    def put(self, key, value):
        if key in self.cache: self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)
```

---

## Key Patterns

| Pattern | Problems |
|---------|----------|
| Two Pointers | Palindrome, Reverse |
| Hash Map | Two Sum |
| Stack | Valid Parentheses |
| Binary Search | Sorted arrays |
| Sliding Window | Subarray problems |
| DP | Optimization |

**Practice 2-3 problems daily on LeetCode!**
