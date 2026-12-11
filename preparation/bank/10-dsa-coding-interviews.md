# 10 — DSA & Coding Interviews

## Part I — DSA Fundamentals

<details>
<summary><strong>1. What are Data Structures and Algorithms?</strong></summary>

### Interview-ready answer

A data structure organizes data so that operations such as searching, inserting, deleting, and updating can be performed efficiently.

An algorithm is a sequence of steps used to solve a problem.

Examples:

| Data Structure | Typical use |
|---|---|
| Array | Indexed access |
| List | Ordered collection |
| HashMap | Key-value lookup |
| HashSet | Uniqueness and membership |
| Stack | LIFO processing |
| Queue | FIFO processing |
| LinkedList | Node-based traversal |
| Tree | Hierarchical data |
| Graph | Relationships and networks |
| Heap | Priority-based retrieval |

### Four-part understanding

**Naive:** A data structure is how we store information; an algorithm is how we process it.

**Expert:** Choose a structure based on the operations the application performs most frequently.

**Deep dive:**

For example, suppose we need to determine whether a user ID exists.

Using a list:

```java
List<Long> userIds = new ArrayList<>();

boolean exists = userIds.contains(1001L);
```

This requires a linear search: O(n).

Using a HashSet:

```java
Set<Long> userIds = new HashSet<>();

boolean exists = userIds.contains(1001L);
```

This is O(1) average-case lookup.

### Follow-up questions

1. Is a HashMap always faster than a List?
   - No. For small collections or sequential access, a list may be simpler and more efficient.
2. What determines data structure selection?
   - Access patterns, operation frequency, memory, ordering, and concurrency requirements.
3. Can one problem have multiple optimal solutions?
   - Yes. The best solution depends on constraints and trade-offs.

</details>

<details>
<summary><strong>2. Time and space complexity — Big O</strong></summary>

### Interview-ready answer

Big O describes how an algorithm's resource requirements grow as input size increases.

Common complexities:

| Complexity | Name | Example |
|---|---|---|
| O(1) | Constant | Array index access |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Array traversal |
| O(n log n) | Linearithmic | Efficient comparison sorting |
| O(n²) | Quadratic | Nested loops |
| O(2ⁿ) | Exponential | Basic subset enumeration |
| O(n!) | Factorial | Permutation enumeration |

### Four-part understanding

**Naive:** If the input doubles, how much more work does the algorithm perform?

**Expert:** Analyze time and space separately. Consider best, average, and worst cases where relevant.

**Deep dive:**

Example 1:

```java
for (int i = 0; i < n; i++) {
    System.out.println(i);
}
```

Time: O(n).

Example 2:

```java
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        System.out.println(i + "," + j);
    }
}
```

Time: O(n²).

Example 3:

```java
for (int i = 1; i < n; i *= 2) {
    System.out.println(i);
}
```

Time: O(log n).

Example 4:

```java
for (int i = 0; i < n; i++) {
    for (int j = 1; j < n; j *= 2) {
        System.out.println(i + "," + j);
    }
}
```

Time: O(n log n).

### Space complexity

```java
int[] copy = new int[n];
```

Additional space: O(n).

```java
int sum = 0;
```

Additional space: O(1).

### Follow-up questions

1. Is O(n) always better than O(n²)?
   - For sufficiently large inputs, generally yes, but constants and actual constraints matter.
2. What is auxiliary space?
   - Extra memory used by an algorithm, excluding the input storage depending on the stated convention.
3. What is amortized complexity?
   - Average cost per operation across a sequence of operations, even when individual operations occasionally cost more.

</details>

<details>
<summary><strong>3. Array</strong></summary>

### Interview-ready answer

An array stores elements in contiguous indexed storage, allowing constant-time indexed access.

Java example:

```java
int[] numbers = {10, 20, 30, 40};

System.out.println(numbers[2]); // 30
```

### Four-part understanding

**Naive:** An array is a fixed-size collection where each element has an index.

**Expert:** Array access is O(1), while searching an unsorted array is O(n).

**Deep dive:**

| Operation | Complexity |
|---|---:|
| Access by index | O(1) |
| Update by index | O(1) |
| Search unsorted array | O(n) |
| Insert in middle | O(n) |
| Delete in middle | O(n) |

Insertion and deletion require shifting elements.

### Example: Find the maximum

```java
public static int findMax(int[] numbers) {
    if (numbers == null || numbers.length == 0) {
        throw new IllegalArgumentException(
                "Array must not be empty");
    }

    int max = numbers[0];

    for (int number : numbers) {
        max = Math.max(max, number);
    }

    return max;
}
```

Time: O(n).

Space: O(1).

### Follow-up questions

1. Array vs ArrayList?
   - Array has fixed size; ArrayList dynamically resizes.
2. Why is array access O(1)?
   - The index determines the memory location directly.
3. Why is insertion expensive?
   - Existing elements may need to shift.

</details>

<details>
<summary><strong>4. ArrayList vs LinkedList</strong></summary>

### Interview-ready answer

ArrayList uses a resizable array. LinkedList uses nodes connected through references.

### Comparison

| Operation | ArrayList | LinkedList |
|---|---:|---:|
| Get by index | O(1) | O(n) |
| Add at end | Amortized O(1) | O(1) |
| Add at beginning | O(n) | O(1) |
| Remove at beginning | O(n) | O(1) |
| Search by value | O(n) | O(n) |

### Four-part understanding

**Naive:** ArrayList is like numbered boxes in a row. LinkedList is like a chain where each node points to the next.

**Expert:** ArrayList is generally the better default for most Java application collections because of cache locality and lower per-element memory overhead.

**Deep dive:**

ArrayList resizing:

1. Capacity becomes insufficient.
2. A larger backing array is allocated.
3. Existing elements are copied.
4. New elements are added.

This explains amortized O(1) append behavior.

LinkedList node concept:

```java
class Node<T> {
    T value;
    Node<T> next;
}
```

Java's LinkedList is doubly linked, so each node also maintains a previous reference.

Important nuance: LinkedList insertion is O(1) when the insertion position/node is already known. Finding that position may take O(n).

### Follow-up questions

1. Why is ArrayList often faster in practice?
   - Contiguous storage improves cache locality and reduces object overhead.
2. When would you use LinkedList?
   - When operations at known ends or nodes fit the access pattern; even then, ArrayDeque is often a better queue/deque choice.
3. Is adding to ArrayList always O(1)?
   - No. Individual resizing operations can take O(n); append is amortized O(1).

</details>

<details>
<summary><strong>5. String and StringBuilder</strong></summary>

### Interview-ready answer

String is immutable in Java. StringBuilder provides a mutable sequence of characters.

### Four-part understanding

**Naive:** Every modification to a String creates a new String object.

**Expert:** Use StringBuilder when repeatedly constructing or modifying strings in a single thread.

**Deep dive:**

Avoid:

```java
String result = "";

for (int i = 0; i < 1000; i++) {
    result += i;
}
```

Prefer:

```java
StringBuilder builder = new StringBuilder();

for (int i = 0; i < 1000; i++) {
    builder.append(i);
}

String result = builder.toString();
```

Repeated concatenation can cause unnecessary object creation and copying.

StringBuilder is not synchronized. StringBuffer provides synchronized operations.

### Follow-up questions

1. Why is String immutable?
   - Security, thread safety, string pooling, and predictable hash behavior are important reasons.
2. StringBuilder vs StringBuffer?
   - StringBuilder is generally faster without synchronization; StringBuffer synchronizes its methods.
3. Is `==` appropriate for comparing strings?
   - No, use `equals()` for content comparison.

</details>

<details>
<summary><strong>6. HashMap</strong></summary>

### Interview-ready answer

HashMap stores key-value pairs using hashing.

It calculates a hash from the key, maps that hash to a bucket, and uses equality checks to identify the correct key.

### Four-part understanding

**Naive:** A HashMap lets us find a value using its key rather than searching every entry.

**Expert:** Average-case get and put operations are O(1), subject to a good hash distribution.

**Deep dive:**

```java
Map<String, Integer> counts = new HashMap<>();

counts.put("Java", 5);
counts.put("Python", 3);

System.out.println(counts.get("Java"));
```

Conceptual internal flow:

```text
put("Java", 5)
      |
      v
hash("Java")
      |
      v
Calculate bucket index
      |
      v
Find bucket
      |
      v
Insert or update node
```

When multiple keys map to the same bucket, a collision occurs.

Modern Java HashMap uses linked nodes and can treeify heavily populated buckets under suitable conditions.

Important concepts:
- `hashCode()`.
- `equals()`.
- Capacity.
- Load factor.
- Resizing.
- Collision handling.
- Mutable keys.

### Mutable key problem

Avoid using a mutable object as a HashMap key if fields used by `equals()` and `hashCode()` can change.

Changing a key's hash after insertion can make its entry difficult to locate.

### Follow-up questions

1. Why override both equals and hashCode?
   - Equal objects must have equal hash codes.
2. What happens during a collision?
   - Entries share a bucket and are distinguished using equality checks.
3. Is HashMap thread-safe?
   - No. Use ConcurrentHashMap or another appropriate synchronization strategy for concurrent access.

</details>

<details>
<summary><strong>7. HashSet</strong></summary>

### Interview-ready answer

HashSet stores unique elements and is backed by a HashMap implementation.

### Example

```java
Set<String> names = new HashSet<>();

names.add("Alice");
names.add("Bob");
names.add("Alice");

System.out.println(names.size()); // 2
```

### Four-part understanding

**Naive:** A Set does not allow duplicate elements.

**Expert:** HashSet offers average O(1) add, remove, and contains operations.

**Deep dive:**

Conceptually:

```java
Map<E, Object> map;
```

The set stores elements as map keys and uses a shared placeholder value.

### Follow-up questions

1. HashSet vs TreeSet?
   - HashSet is hash-based; TreeSet maintains sorted order.
2. How does HashSet identify duplicates?
   - Hashing and equality checks.
3. Is HashSet ordered?
   - No guaranteed iteration order.

</details>

<details>
<summary><strong>8. Two Sum</strong></summary>

### Problem

Given an integer array and a target, return the indices of two numbers whose sum equals the target.

Example:

```text
Input:  [2, 7, 11, 15]
Target: 9

Output: [0, 1]
```

### Approach 1 — Naive

Try every pair.

```java
public static int[] twoSumBruteForce(
        int[] numbers, int target) {

    for (int i = 0; i < numbers.length; i++) {
        for (int j = i + 1; j < numbers.length; j++) {

            if (numbers[i] + numbers[j] == target) {
                return new int[]{i, j};
            }
        }
    }

    return new int[0];
}
```

Time: O(n²).

Space: O(1).

### Approach 2 — Expert

Use a HashMap to remember previously seen values.

```java
public static int[] twoSum(
        int[] numbers, int target) {

    Map<Integer, Integer> seen = new HashMap<>();

    for (int i = 0; i < numbers.length; i++) {

        int complement = target - numbers[i];

        if (seen.containsKey(complement)) {
            return new int[]{
                    seen.get(complement),
                    i
            };
        }

        seen.put(numbers[i], i);
    }

    return new int[0];
}
```

Time: O(n) average.

Space: O(n).

### Deep dive

For each number:

```text
Current number = 7
Target         = 9
Complement     = 2
```

If 2 is already in the map, we found the pair.

Notice that the current number is checked before being inserted. This prevents an element from being paired with itself when the target is twice that value.

### Follow-up questions

1. What if duplicates exist?
   - The map retains an earlier index, allowing two different positions to match.
2. What if the array is sorted?
   - A two-pointer solution is possible in O(n) time and O(1) extra space.
3. What if all pairs must be returned?
   - Modify the algorithm to collect every valid pair and handle duplicate-value semantics explicitly.

</details>

<details>
<summary><strong>9. First non-repeating character</strong></summary>

### Problem

Find the first character that occurs exactly once.

Example:

```text
Input:  "swiss"
Output: 'w'
```

### Approach 1 — Naive

For every character, count how often it occurs.

```java
public static Character firstUniqueNaive(String input) {

    for (int i = 0; i < input.length(); i++) {

        char current = input.charAt(i);
        int count = 0;

        for (int j = 0; j < input.length(); j++) {
            if (input.charAt(j) == current) {
                count++;
            }
        }

        if (count == 1) {
            return current;
        }
    }

    return null;
}
```

Time: O(n²).

Space: O(1), assuming a fixed character domain.

### Approach 2 — Expert

Use a frequency map.

```java
public static Character firstUnique(String input) {

    Map<Character, Integer> frequency = new HashMap<>();

    for (char ch : input.toCharArray()) {
        frequency.merge(ch, 1, Integer::sum);
    }

    for (char ch : input.toCharArray()) {
        if (frequency.get(ch) == 1) {
            return ch;
        }
    }

    return null;
}
```

Time: O(n) average.

Space: O(k), where k is the number of distinct characters.

### Deep dive

Two passes are important:

1. First pass determines frequencies.
2. Second pass preserves original input order and finds the first unique character.

A HashMap alone does not guarantee insertion order. The second pass through the original string avoids relying on map iteration order.

### Follow-up questions

1. Can this be solved with an array?
   - Yes, for a known bounded character set, such as ASCII.
2. Why is a HashSet alone insufficient?
   - It tells us membership, not the complete frequency required for the first unique character.
3. What about Unicode?
   - Java `char` represents a UTF-16 code unit. For full Unicode code-point handling, use `codePoints()` and integer keys.

</details>

<details>
<summary><strong>10. Sliding window</strong></summary>

### Interview-ready answer

Sliding window is a technique for processing contiguous subarrays or substrings without repeatedly examining the same elements.

### Example: Maximum sum of a subarray of size K

Input:

```text
[2, 1, 5, 1, 3, 2]
K = 3
```

Possible windows:

```text
[2, 1, 5] = 8
[1, 5, 1] = 7
[5, 1, 3] = 9
[1, 3, 2] = 6
```

Answer: 9.

### Java implementation

```java
public static int maxWindowSum(int[] numbers, int k) {

    if (numbers == null || k <= 0 || k > numbers.length) {
        throw new IllegalArgumentException();
    }

    int windowSum = 0;

    for (int i = 0; i < k; i++) {
        windowSum += numbers[i];
    }

    int maxSum = windowSum;

    for (int right = k; right < numbers.length; right++) {

        windowSum += numbers[right];
        windowSum -= numbers[right - k];

        maxSum = Math.max(maxSum, windowSum);
    }

    return maxSum;
}
```

Time: O(n).

Space: O(1).

### Follow-up questions

1. Fixed vs variable sliding window?
   - Fixed window maintains a constant size; variable window expands and contracts based on a condition.
2. Is sliding window useful for arbitrary subarrays?
   - It is especially useful for contiguous ranges, but the validity of a particular optimization depends on the problem's constraints.
3. Can it solve longest substring without repeating characters?
   - Yes, with a variable window and a set or last-seen index map.

</details>

<details>
<summary><strong>11. Two pointers</strong></summary>

### Interview-ready answer

Two pointers use two indexes to traverse a collection, often from opposite ends or at different speeds.

### Example: Check palindrome

```java
public static boolean isPalindrome(String input) {

    int left = 0;
    int right = input.length() - 1;

    while (left < right) {

        if (input.charAt(left) != input.charAt(right)) {
            return false;
        }

        left++;
        right--;
    }

    return true;
}
```

Time: O(n).

Space: O(1).

### Deep dive

Common uses:
- Reverse an array.
- Find pairs in a sorted array.
- Remove duplicates in-place.
- Detect a cycle in a linked list.
- Partition arrays.

### Follow-up questions

1. Why does two-pointer work well on sorted arrays?
   - Ordering lets us decide which pointer to move.
2. Is it always O(n)?
   - Many common implementations are O(n), but complexity depends on the pointer movement and nested processing.
3. Two pointers vs sliding window?
   - Sliding window is a specialized approach for maintaining a contiguous range.

</details>

<details>
<summary><strong>12. Longest substring without repeating characters</strong></summary>

### Problem

Given a string, find the length of the longest substring without duplicate characters.

Example:

```text
Input: "ABCABCBB"
Output: 3
```

One valid longest substring is `ABC`.

### Approach 1 — Naive

Generate every possible substring and check for duplicates.

Time: O(n³) in a straightforward implementation.

### Approach 2 — Expert

Use a sliding window and a map of each character's latest index.

```java
public static int lengthOfLongestSubstring(String input) {

    Map<Character, Integer> lastSeen = new HashMap<>();

    int left = 0;
    int maxLength = 0;

    for (int right = 0; right < input.length(); right++) {

        char current = input.charAt(right);

        Integer previous = lastSeen.get(current);

        if (previous != null && previous >= left) {
            left = previous + 1;
        }

        lastSeen.put(current, right);

        maxLength = Math.max(
                maxLength,
                right - left + 1
        );
    }

    return maxLength;
}
```

Time: O(n) average.

Space: O(k).

### Deep dive

The window represents a substring without repeated characters.

```text
A B C A B C B B
      ^
      duplicate A

Move left pointer past previous A.
```

The condition `previous >= left` is important. An old occurrence outside the current window should not move the left pointer backwards.

### Follow-up questions

1. Why use a HashMap instead of a HashSet?
   - The map lets us jump directly past the previous duplicate.
2. Why use `previous >= left`?
   - It ensures the previous occurrence belongs to the current window.
3. How would you handle all Unicode code points?
   - Iterate using code points and use integer keys or a suitable indexed representation.

</details>

# Part II — Stack, Queue and Linked List

<details>
<summary><strong>13. Stack</strong></summary>

### Interview-ready answer

A stack follows Last In, First Out (LIFO).

Operations:
- push
- pop
- peek

### Example

```java
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);
stack.push(20);
stack.push(30);

System.out.println(stack.pop());  // 30
System.out.println(stack.peek()); // 20
```

Prefer ArrayDeque for typical stack use rather than the legacy Stack class.

### Use cases

- Balanced brackets.
- Undo/redo.
- Expression evaluation.
- Depth-first search.
- Function call stack.

### Follow-up questions

1. Stack vs Queue?
   - Stack is LIFO; queue is FIFO.
2. Why use ArrayDeque?
   - Efficient operations without legacy Stack synchronization overhead.
3. What is stack overflow?
   - Excessive call-stack usage, often caused by deep or infinite recursion.

</details>

<details>
<summary><strong>14. Balanced brackets</strong></summary>

### Problem

Determine whether brackets are balanced.

```text
Input:  "{[()]}"
Output: true

Input:  "{[(])}"
Output: false
```

### Java solution

```java
public static boolean isBalanced(String input) {

    Deque<Character> stack = new ArrayDeque<>();

    for (char ch : input.toCharArray()) {

        if (ch == '(' || ch == '{' || ch == '[') {
            stack.push(ch);
            continue;
        }

        if (ch == ')' || ch == '}' || ch == ']') {

            if (stack.isEmpty()) {
                return false;
            }

            char open = stack.pop();

            boolean matches =
                    (open == '(' && ch == ')') ||
                    (open == '{' && ch == '}') ||
                    (open == '[' && ch == ']');

            if (!matches) {
                return false;
            }
        }
    }

    return stack.isEmpty();
}
```

Time: O(n).

Space: O(n).

### Follow-up questions

1. Why use a stack?
   - The most recently opened bracket must be closed first.
2. What if the string contains letters?
   - Ignore non-bracket characters if that is the problem definition.
3. What if brackets must be validated across multiple input chunks?
   - Preserve stack state between chunks.

</details>

<details>
<summary><strong>15. Queue</strong></summary>

### Interview-ready answer

A queue follows First In, First Out (FIFO).

### Java example

```java
Queue<String> queue = new ArrayDeque<>();

queue.offer("A");
queue.offer("B");
queue.offer("C");

System.out.println(queue.poll()); // A
System.out.println(queue.peek()); // B
```

### Use cases

- Task scheduling.
- Breadth-first search.
- Request buffering.
- Producer-consumer workflows.

### Follow-up questions

1. Queue vs PriorityQueue?
   - Queue usually follows insertion order; PriorityQueue retrieves based on priority ordering.
2. What is a bounded queue?
   - A queue with a fixed capacity, useful for controlling memory and backpressure.
3. Why use offer instead of add?
   - `offer` reports failure when capacity is unavailable in bounded queue implementations; `add` may throw.

</details>

<details>
<summary><strong>16. Linked list</strong></summary>

### Interview-ready answer

A linked list stores elements in nodes connected by references.

### Node example

```java
class ListNode {
    int value;
    ListNode next;

    ListNode(int value) {
        this.value = value;
    }
}
```

### Four-part understanding

**Naive:** Each node stores a value and a reference to another node.

**Expert:** Access by position is O(n), but insertion after a known node is O(1).

**Deep dive:**

```text
10 -> 20 -> 30 -> 40 -> null
```

Important operations:
- Traversal.
- Insertion.
- Deletion.
- Reversal.
- Cycle detection.
- Middle element.

### Follow-up questions

1. Why is linked-list index access O(n)?
   - It requires traversing nodes from an endpoint.
2. Singly vs doubly linked?
   - Singly has a next reference; doubly also has a previous reference.
3. What is a sentinel node?
   - A dummy node that simplifies edge-case handling.

</details>

<details>
<summary><strong>17. Reverse a linked list</strong></summary>

### Problem

```text
Input:
10 -> 20 -> 30 -> null

Output:
30 -> 20 -> 10 -> null
```

### Java solution

```java
public static ListNode reverse(ListNode head) {

    ListNode previous = null;
    ListNode current = head;

    while (current != null) {

        ListNode next = current.next;

        current.next = previous;

        previous = current;
        current = next;
    }

    return previous;
}
```

Time: O(n).

Space: O(1).

### Deep dive

At every iteration:
1. Save the next node.
2. Reverse the current pointer.
3. Move previous forward.
4. Move current forward.

Do not overwrite `current.next` before saving the original next node.

### Follow-up questions

1. Can it be recursive?
   - Yes, but recursive reversal uses O(n) call-stack space.
2. What if the list is empty?
   - Return null.
3. What if there is only one node?
   - The same algorithm returns that node.

</details>

<details>
<summary><strong>18. Find middle of linked list in one traversal</strong></summary>

### Problem

Find the middle node without counting the list length first.

### Expert solution: slow and fast pointers

```java
public static ListNode findMiddle(ListNode head) {

    ListNode slow = head;
    ListNode fast = head;

    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }

    return slow;
}
```

Time: O(n).

Space: O(1).

### Deep dive

```text
1 -> 2 -> 3 -> 4 -> 5

Slow: moves one step
Fast: moves two steps

When fast reaches the end,
slow is at the middle.
```

For an even-sized list, this implementation returns the second middle node.

### Follow-up questions

1. Why does it work?
   - Fast travels twice as quickly as slow.
2. What if the list has an even number of nodes?
   - This implementation returns the second middle.
3. Can the first middle be returned?
   - Adjust the loop condition and pointer initialization appropriately.

</details>

<details>
<summary><strong>19. Detect cycle in a linked list</strong></summary>

### Problem

Determine whether a linked list contains a cycle.

### Java solution: Floyd's algorithm

```java
public static boolean hasCycle(ListNode head) {

    ListNode slow = head;
    ListNode fast = head;

    while (fast != null && fast.next != null) {

        slow = slow.next;
        fast = fast.next.next;

        if (slow == fast) {
            return true;
        }
    }

    return false;
}
```

Time: O(n).

Space: O(1).

### Deep dive

If a cycle exists, the fast pointer eventually catches the slow pointer.

The algorithm uses constant extra space instead of storing visited nodes in a HashSet.

### Follow-up questions

1. Can you find where the cycle starts?
   - After detecting the cycle, reset one pointer to the head and move both one step at a time.
2. Can you calculate cycle length?
   - After the pointers meet, traverse the cycle until returning to the same node.
3. Why not use HashSet?
   - HashSet works but uses O(n) additional memory.

</details>

# Part III — Searching and Sorting

<details>
<summary><strong>20. Linear search</strong></summary>

### Interview-ready answer

Linear search checks elements sequentially until the target is found or the collection is exhausted.

```java
public static int linearSearch(int[] numbers, int target) {

    for (int i = 0; i < numbers.length; i++) {
        if (numbers[i] == target) {
            return i;
        }
    }

    return -1;
}
```

Time: O(n).

Space: O(1).

### Follow-up questions

1. When is linear search appropriate?
   - Small or unsorted collections.
2. Can linear search be used on linked lists?
   - Yes.
3. What is its worst case?
   - The target is absent or at the last position.

</details>

<details>
<summary><strong>21. Binary search</strong></summary>

### Interview-ready answer

Binary search repeatedly divides a sorted search space in half.

### Java solution

```java
public static int binarySearch(int[] numbers, int target) {

    int left = 0;
    int right = numbers.length - 1;

    while (left <= right) {

        int mid = left + (right - left) / 2;

        if (numbers[mid] == target) {
            return mid;
        }

        if (numbers[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return -1;
}
```

Time: O(log n).

Space: O(1).

### Deep dive

The input must be sorted according to the ordering used by the search.

The expression:

```java
left + (right - left) / 2
```

avoids the potential integer overflow of `(left + right) / 2`.

### Follow-up questions

1. Why O(log n)?
   - The remaining search space is halved each iteration.
2. Can binary search work on a linked list efficiently?
   - Not generally, because accessing the middle is not O(1).
3. What if duplicates exist?
   - Standard binary search may return any matching index; use boundary-search variants for first or last occurrence.

</details>

<details>
<summary><strong>22. Sorting algorithms</strong></summary>

### Interview-ready comparison

| Algorithm | Average time | Worst time | Stable? |
|---|---:|---:|---|
| Bubble Sort | O(n²) | O(n²) | Yes |
| Selection Sort | O(n²) | O(n²) | No |
| Insertion Sort | O(n²) | O(n²) | Yes |
| Merge Sort | O(n log n) | O(n log n) | Yes |
| Quick Sort | O(n log n) | O(n²) | Usually no |
| Heap Sort | O(n log n) | O(n log n) | No |

### Four-part understanding

**Naive:** Sorting arranges elements in ascending or descending order.

**Expert:** Choose a sorting algorithm based on input size, stability, memory, and worst-case requirements.

**Deep dive:**

Bubble Sort repeatedly swaps adjacent elements in the wrong order.

Merge Sort divides the input, sorts both halves, and merges them.

Quick Sort partitions around a pivot and recursively sorts the partitions.

### Follow-up questions

1. What is stable sorting?
   - Equal elements preserve their relative order.
2. Why is merge sort useful?
   - Predictable O(n log n) time and stability.
3. What does Java use for sorting?
   - Java's object-array sorting uses TimSort; primitive array sorting uses implementation-specific optimized algorithms. Details vary by JDK version.

</details>

# Part IV — Trees and Graphs

<details>
<summary><strong>23. Binary tree</strong></summary>

### Interview-ready answer

A binary tree is a hierarchical data structure in which each node has at most two children.

```text
       10
      /  \
     5    15
    / \     \
   2   7     20
```

### Node model

```java
class TreeNode {
    int value;
    TreeNode left;
    TreeNode right;

    TreeNode(int value) {
        this.value = value;
    }
}
```

### Follow-up questions

1. Binary tree vs binary search tree?
   - A BST maintains ordering constraints between left and right subtrees.
2. What is a balanced tree?
   - A tree whose height remains controlled relative to the number of nodes.
3. What is tree height?
   - The number of edges or nodes on the longest root-to-leaf path, depending on convention.

</details>

<details>
<summary><strong>24. Tree traversal</strong></summary>

### Traversal types

For the tree:

```text
       10
      /  \
     5    15
    / \
   2   7
```

| Traversal | Result |
|---|---|
| Preorder | 10, 5, 2, 7, 15 |
| Inorder | 2, 5, 7, 10, 15 |
| Postorder | 2, 7, 5, 15, 10 |
| Level order | 10, 5, 15, 2, 7 |

### Java example: inorder

```java
public static void inorder(TreeNode root) {

    if (root == null) {
        return;
    }

    inorder(root.left);
    System.out.println(root.value);
    inorder(root.right);
}
```

Time: O(n).

Space: O(h) call stack, where h is tree height.

### Follow-up questions

1. Which traversal returns sorted values for a BST?
   - Inorder.
2. Which traversal is useful for copying a tree?
   - Preorder can be useful because the root is processed before its children.
3. Which traversal is useful for deleting a tree?
   - Postorder, because children can be processed before their parent.

</details>

<details>
<summary><strong>25. Binary Search Tree</strong></summary>

### Interview-ready answer

A Binary Search Tree maintains an ordering rule:

- Values smaller than a node are stored in its left subtree.
- Values larger than a node are stored in its right subtree.

Duplicate handling depends on the implementation.

### Complexity

| Operation | Balanced | Skewed |
|---|---:|---:|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |

### Follow-up questions

1. Why can a BST become O(n)?
   - Insertion order can produce a skewed tree.
2. How can we maintain balance?
   - Use self-balancing structures such as AVL or Red-Black trees.
3. Is HashMap a BST?
   - No. It is hash-based, although Java HashMap can use tree bins in heavily collided buckets.

</details>

<details>
<summary><strong>26. Heap and PriorityQueue</strong></summary>

### Interview-ready answer

A heap is a specialized tree-based structure that efficiently exposes the minimum or maximum element.

Java PriorityQueue is a heap-based priority queue.

Example:

```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>();

minHeap.offer(30);
minHeap.offer(10);
minHeap.offer(20);

System.out.println(minHeap.poll()); // 10
```

Max heap:

```java
PriorityQueue<Integer> maxHeap =
        new PriorityQueue<>(Comparator.reverseOrder());
```

### Complexity

| Operation | Complexity |
|---|---:|
| Peek | O(1) |
| Insert | O(log n) |
| Remove top | O(log n) |
| Search arbitrary value | O(n) |

### Use cases

- Top K elements.
- Scheduling.
- Dijkstra's shortest path.
- Merging sorted lists.

### Follow-up questions

1. Heap vs BST?
   - Heap efficiently exposes an extreme value; BST supports ordered search.
2. How do you find the largest K elements?
   - Maintain a min heap of size K.
3. Is PriorityQueue thread-safe?
   - No. Use an appropriate concurrent priority queue when required.

</details>

<details>
<summary><strong>27. Graph</strong></summary>

### Interview-ready answer

A graph consists of vertices (nodes) and edges (connections).

Graphs can be:
- Directed or undirected.
- Weighted or unweighted.
- Cyclic or acyclic.

### Example

```text
A ---- B
|      |
|      |
C ---- D
```

### Representations

Adjacency list:

```java
Map<String, List<String>> graph = new HashMap<>();

graph.put("A", List.of("B", "C"));
graph.put("B", List.of("A", "D"));
graph.put("C", List.of("A", "D"));
graph.put("D", List.of("B", "C"));
```

Adjacency matrix:

```text
    A B C D
A   0 1 1 0
B   1 0 0 1
C   1 0 0 1
D   0 1 1 0
```

### Follow-up questions

1. Adjacency list vs matrix?
   - List is generally more space-efficient for sparse graphs; matrix supports fast edge lookup.
2. What is a directed graph?
   - Edges have direction.
3. Where are graphs used?
   - Network routing, dependencies, social networks, and service relationships.

</details>

<details>
<summary><strong>28. BFS and DFS</strong></summary>

### Breadth-First Search

BFS explores neighbors level by level.

Uses a queue.

```java
public static void bfs(
        Map<String, List<String>> graph,
        String start) {

    Queue<String> queue = new ArrayDeque<>();
    Set<String> visited = new HashSet<>();

    queue.offer(start);
    visited.add(start);

    while (!queue.isEmpty()) {

        String node = queue.poll();

        System.out.println(node);

        for (String neighbor :
                graph.getOrDefault(node, List.of())) {

            if (visited.add(neighbor)) {
                queue.offer(neighbor);
            }
        }
    }
}
```

Time: O(V + E).

Space: O(V).

### Depth-First Search

DFS explores one path deeply before backtracking.

```java
public static void dfs(
        Map<String, List<String>> graph,
        String node,
        Set<String> visited) {

    if (!visited.add(node)) {
        return;
    }

    System.out.println(node);

    for (String neighbor :
            graph.getOrDefault(node, List.of())) {

        dfs(graph, neighbor, visited);
    }
}
```

Time: O(V + E).

Space: O(V), including recursion stack and visited state.

### Follow-up questions

1. Which finds shortest paths in an unweighted graph?
   - BFS.
2. Which is useful for dependency traversal?
   - DFS is useful, especially with cycle detection and topological sorting.
3. What happens if you omit visited tracking?
   - Cycles can cause infinite traversal.

</details>

# Part V — Recursion and Dynamic Programming

<details>
<summary><strong>29. Recursion</strong></summary>

### Interview-ready answer

Recursion occurs when a method calls itself to solve a smaller version of the same problem.

A recursive solution needs:
- Base case.
- Recursive case.
- Progress toward termination.

### Example: Factorial

```java
public static long factorial(int n) {

    if (n < 0) {
        throw new IllegalArgumentException();
    }

    if (n <= 1) {
        return 1;
    }

    return n * factorial(n - 1);
}
```

Time: O(n).

Space: O(n) due to recursive calls.

### Follow-up questions

1. What is a base case?
   - The condition that terminates recursion.
2. What is stack overflow?
   - Excessive recursive or method-call depth exhausts the call stack.
3. Can recursion be converted to iteration?
   - Often yes, using loops or an explicit stack.

</details>

<details>
<summary><strong>30. Dynamic Programming</strong></summary>

### Interview-ready answer

Dynamic programming solves problems by reusing results of overlapping subproblems.

Two common approaches:
- Memoization: top-down recursion with caching.
- Tabulation: bottom-up iterative computation.

### Example: Fibonacci

Naive recursion:

```java
public static int fibNaive(int n) {

    if (n <= 1) {
        return n;
    }

    return fibNaive(n - 1) + fibNaive(n - 2);
}
```

Time: O(2^n) approximately.

Memoization:

```java
public static int fib(
        int n,
        Map<Integer, Integer> memo) {

    if (n <= 1) {
        return n;
    }

    if (memo.containsKey(n)) {
        return memo.get(n);
    }

    int result =
            fib(n - 1, memo) +
            fib(n - 2, memo);

    memo.put(n, result);

    return result;
}
```

Time: O(n).

Space: O(n).

### Follow-up questions

1. What makes a problem suitable for DP?
   - Overlapping subproblems and optimal substructure.
2. Memoization vs tabulation?
   - Memoization is top-down; tabulation is bottom-up.
3. Is DP always faster?
   - It can improve exponential repeated computation, but requires memory and careful state design.

</details>

# Part VI — Additional Interview Coding Questions

<details>
<summary><strong>31. Parse "$123,840/y" into an integer</strong></summary>

### Problem

Input:

```text
$123,840/y
```

Output:

```text
123840
```

### Java solution

```java
public static int parseAmount(String input) {

    String digits = input.replaceAll("[^0-9]", "");

    return Integer.parseInt(digits);
}
```

Time: O(n).

Space: O(n).

### Senior-level considerations

This solution assumes the input contains only one positive numeric amount and that the result fits into an integer.

For larger monetary values, use `long` or `BigDecimal`, depending on the business meaning.

### Follow-up questions

1. How do you handle negative values?
   - Preserve and validate the sign instead of removing every non-digit.
2. What if the value exceeds Integer.MAX_VALUE?
   - Use `Long.parseLong` or a decimal representation.
3. How do you validate the format?
   - Use an explicit grammar or regular expression rather than blindly stripping characters.

</details>

<details>
<summary><strong>32. Factorial and first 10 digits</strong></summary>

### Problem

Calculate factorial N and return the first 10 digits.

### Important issue

Factorial grows very quickly. A `long` overflows for relatively small values.

For arbitrary values, use BigInteger:

```java
public static BigInteger factorial(int n) {

    if (n < 0) {
        throw new IllegalArgumentException();
    }

    BigInteger result = BigInteger.ONE;

    for (int i = 2; i <= n; i++) {
        result = result.multiply(BigInteger.valueOf(i));
    }

    return result;
}
```

Extract the first ten digits:

```java
public static String firstTenDigits(BigInteger value) {

    String digits = value.toString();

    return digits.substring(
            0,
            Math.min(10, digits.length())
    );
}
```

### Complexity

The simple loop performs O(n) multiplications, but the actual cost depends on the growing number of digits and BigInteger multiplication algorithms.

### Follow-up questions

1. Why BigInteger?
   - It supports arbitrary-precision integers.
2. Can we calculate factorial using recursion?
   - Yes, but iterative calculation avoids deep call-stack usage.
3. How do you verify correctness?
   - Compare against known small factorial values and test boundary cases.

</details>

<details>
<summary><strong>33. Convert a number to binary and find the longest consecutive zero sequence</strong></summary>

### Problem

For a positive integer, convert it to binary and find the longest consecutive run of zeros.

### Java solution

```java
public static int longestZeroRun(int number) {

    String binary = Integer.toBinaryString(number);

    int current = 0;
    int longest = 0;

    for (char bit : binary.toCharArray()) {

        if (bit == '0') {
            current++;
            longest = Math.max(longest, current);
        } else {
            current = 0;
        }
    }

    return longest;
}
```

Time: O(log n) for positive integers.

Space: O(log n).

### Example

```text
Number:  529
Binary:  1000010001
Longest zero run: 4
```

### Follow-up questions

1. What if the input is negative?
   - Define whether the problem expects signed two's-complement representation or positive values only.
2. Can it be done with bit operations?
   - Yes, with a carefully defined bit-width and representation.
3. What if leading zeros count?
   - Define the representation width explicitly.

</details>

<details>
<summary><strong>34. Compare Long objects correctly</strong></summary>

### Problem

Why can this work in one test but fail elsewhere?

```java
Long a = 100L;
Long b = 100L;

System.out.println(a == b);
```

### Interview-ready answer

`==` compares object references when both operands are boxed objects. `equals()` compares values.

```java
Long a = 1000L;
Long b = 1000L;

System.out.println(a.equals(b)); // true
```

### Deep dive

Java caches certain boxed values, including Long values from -128 to 127 by default.

This may make reference equality appear to work for some values.

Never depend on that behavior for numeric equality.

### Follow-up questions

1. What is unboxing?
   - Converting a wrapper object into its primitive value.
2. Can `a == 100L` compare values?
   - The wrapper may be unboxed for the comparison.
3. What if a Long is null?
   - Unboxing it causes NullPointerException.

</details>

<details>
<summary><strong>35. Java Stream.toList() vs Collectors.toList()</strong></summary>

### Interview-ready answer

`Stream.toList()` returns an unmodifiable list.

`Collectors.toList()` does not guarantee a particular implementation or mutability contract, although common implementations return a mutable ArrayList.

### Example

```java
List<String> result = Stream.of("A", "B")
        .toList();

// UnsupportedOperationException
// result.add("C");
```

Mutable result:

```java
List<String> result = Stream.of("A", "B")
        .collect(Collectors.toCollection(ArrayList::new));

result.add("C");
```

### Follow-up questions

1. Why does `toList()` throw on add?
   - The returned list is unmodifiable.
2. Does `Collectors.toList()` guarantee ArrayList?
   - No.
3. How do you guarantee a mutable ArrayList?
   - Use `Collectors.toCollection(ArrayList::new)`.

</details>

<details>
<summary><strong>36. Remove an element from a list safely</strong></summary>

### Problem

This can throw ConcurrentModificationException:

```java
for (String value : values) {
    if (value.equals("A")) {
        values.remove(value);
    }
}
```

### Correct approaches

Iterator:

```java
Iterator<String> iterator = values.iterator();

while (iterator.hasNext()) {

    String value = iterator.next();

    if (value.equals("A")) {
        iterator.remove();
    }
}
```

removeIf:

```java
values.removeIf("A"::equals);
```

### Follow-up questions

1. Does ConcurrentModificationException always mean multiple threads?
   - No. It can occur in single-threaded code when modifying a fail-fast collection during iteration.
2. Is fail-fast behavior guaranteed?
   - No. It is best-effort bug detection, not a concurrency guarantee.
3. How do you handle concurrent modifications?
   - Use appropriate concurrent collections or synchronization.

</details>

# Part VII — Java 21 Coding Practices

<details>
<summary><strong>37. Use modern Java features appropriately</strong></summary>

### Records

Useful for immutable data carriers:

```java
record Employee(
        Long id,
        String name,
        String department
) {}
```

### Switch expressions

```java
String description = switch (status) {
    case OPEN -> "Waiting";
    case IN_PROGRESS -> "Being processed";
    case COMPLETED -> "Finished";
};
```

### Pattern matching for instanceof

```java
if (object instanceof String text) {
    System.out.println(text.length());
}
```

### Sealed types

```java
sealed interface PaymentResult
        permits PaymentSuccess, PaymentFailure {}

record PaymentSuccess(String reference)
        implements PaymentResult {}

record PaymentFailure(String reason)
        implements PaymentResult {}
```

### Virtual threads

For suitable blocking workloads:

```java
try (var executor =
        Executors.newVirtualThreadPerTaskExecutor()) {

    Future<String> future = executor.submit(
            () -> callRemoteService()
    );

    System.out.println(future.get());
}
```

Virtual threads reduce the cost of managing large numbers of blocking tasks. They do not increase database capacity or remove the need for concurrency limits.

</details>

# Part VIII — Coding Interview Strategy

<details>
<summary><strong>38. How to solve a coding question</strong></summary>

Follow this sequence:

1. Restate the problem.
2. Clarify constraints and edge cases.
3. Work through a small example.
4. Explain the naive solution.
5. Identify the bottleneck.
6. Choose a better data structure or algorithm.
7. Write clean Java code.
8. Test normal and edge cases.
9. Explain time and space complexity.
10. Discuss alternatives.

### Example edge-case checklist

- Null input.
- Empty input.
- Single element.
- Duplicate elements.
- Negative numbers.
- Integer overflow.
- Very large input.
- Already sorted input.
- No valid answer.
- Multiple valid answers.

</details>

## 39. Common coding interview mistakes

- Coding before understanding the problem.
- Ignoring input constraints.
- Using nested loops when a HashMap or Set can help.
- Forgetting integer overflow.
- Confusing object reference equality with value equality.
- Not handling null or empty input.
- Giving complexity without accounting for auxiliary space.
- Using recursion without considering stack depth.
- Overengineering a simple problem.
- Failing to explain why the solution is correct.

## 40. DSA topic readiness checklist

- [ ] Big O and complexity analysis.
- [ ] Arrays and strings.
- [ ] ArrayList and LinkedList.
- [ ] HashMap and HashSet.
- [ ] Two Sum.
- [ ] First non-repeating character.
- [ ] Sliding window.
- [ ] Two pointers.
- [ ] Longest substring without repeating characters.
- [ ] Stack and balanced brackets.
- [ ] Queue and PriorityQueue.
- [ ] Reverse linked list.
- [ ] Middle of linked list.
- [ ] Cycle detection.
- [ ] Binary search.
- [ ] Sorting algorithms.
- [ ] Binary trees and traversals.
- [ ] Binary search trees.
- [ ] Heap and top-K problems.
- [ ] Graph representations.
- [ ] BFS and DFS.
- [ ] Recursion.
- [ ] Dynamic programming.
- [ ] Java 21 coding practices.
- [ ] Production-oriented edge cases.

## 41. Final interview principle

For senior backend interviews, DSA is not only about solving algorithm puzzles.

You must demonstrate that you can:
- Recognize the correct data structure.
- Improve an inefficient algorithm.
- Explain complexity accurately.
- Write maintainable Java code.
- Handle edge cases.
- Explain why the solution works.
- Relate the same principles to production engineering.

**Remember:** First make the solution correct. Then make it efficient. Finally, make it clear and explainable.
