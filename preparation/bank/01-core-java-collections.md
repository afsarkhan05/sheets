# 01 — Core Java, Collections & Language Fundamentals

## Visual Graphs
### https://designed-to-scale.vercel.app/#/vertical-horizontal/8

<details>
<summary><strong>Q1. What are the main differences between ArrayList and LinkedList?</strong></summary>

### 1. Naive explanation

An ArrayList stores elements in a dynamically growing array.

A LinkedList stores elements as connected nodes. Each node references the previous and next nodes.

Think of ArrayList as numbered seats in a row and LinkedList as a chain of connected people.

### 2. Interview-ready answer

ArrayList is backed by a resizable array, while LinkedList is implemented as a doubly linked list.

ArrayList provides O(1) indexed access, while LinkedList requires O(n) traversal for indexed access.

Adding an element at the end of ArrayList is amortized O(1). Adding at the end of LinkedList is O(1).

Inserting or deleting in the middle of ArrayList generally requires shifting elements. LinkedList can unlink a node in O(1) once its position is known, but finding that position takes O(n).

For most application use cases, ArrayList is preferred because of better memory locality and lower per-element memory overhead.

### 3. Deep technical understanding

**ArrayList internals:**

- Maintains an internal Object array.
- Tracks logical size separately from capacity.
- When capacity is insufficient, it allocates a larger array and copies elements.
- Resizing is occasional, so append operations are amortized O(1).
- Removing an element shifts subsequent elements left.

**LinkedList internals:**

- Each node stores an item reference, previous reference and next reference.
- Adding/removing at either end is O(1).
- Random access is O(n).
- Each element has additional node-object and reference overhead.

| Operation | ArrayList | LinkedList |
|---|---:|---:|
| get(index) | O(1) | O(n) |
| Add at end | Amortized O(1) | O(1) |
| Add at beginning | O(n) | O(1) |
| Remove at beginning | O(n) | O(1) |
| Search by value | O(n) | O(n) |
| Insert after locating position | O(n) shifting | O(1) unlink/link |

### 4. Practical example

```java
List<String> names = new ArrayList<>();
names.add("A");
names.add("B");

String name = names.get(1);
```

For a Spring Boot service returning thousands of database records, ArrayList is usually a sensible default.

### Follow-up questions

**Q: Is LinkedList always faster for insertion?**

No. It is faster only when the node position is already known. Searching for the position still costs O(n). ArrayList can also outperform it because of CPU cache locality.

**Q: Is ArrayList thread-safe?**

No. Concurrent structural modifications require external synchronization or a suitable concurrent collection.

**Q: When would you use LinkedList?**

For workloads involving frequent operations at both ends, although ArrayDeque is often a better choice for queue/deque behavior.

**Q: What happens when ArrayList reaches capacity?**

It allocates a larger backing array and copies existing elements. Exact growth details are implementation-specific.

</details>

<details>
<summary><strong>Q2. What is the difference between HashMap and ConcurrentHashMap?</strong></summary>

### 1. Naive explanation

HashMap is a general-purpose map that is not designed for concurrent modification by multiple threads.

ConcurrentHashMap is designed to allow multiple threads to access and update a map safely.

Imagine multiple cashiers updating one shared record. HashMap does not coordinate those simultaneous updates. ConcurrentHashMap provides the coordination.

### 2. Interview-ready answer

HashMap is not thread-safe. ConcurrentHashMap supports concurrent access and updates.

ConcurrentHashMap uses a combination of CAS operations, synchronized coordination on individual bins when necessary, and volatile memory semantics.

It generally allows concurrent reads and updates to different parts of the map without locking the entire map.

ConcurrentHashMap does not permit null keys or null values. HashMap permits one null key and multiple null values.

### 3. Deep technical understanding

**HashMap:**

- Computes a hash from the key.
- Uses the hash to identify a bucket.
- Handles collisions using linked nodes and, under qualifying conditions, tree bins.
- Resizes when its threshold is exceeded.
- Concurrent structural updates can cause lost updates or inconsistent behavior.

**ConcurrentHashMap:**

Modern Java implementations use:

- CAS for certain empty-bin insertions.
- Synchronization at bin level for contended updates.
- Volatile reads and writes for visibility.
- Tree bins for heavily collided buckets.
- Cooperative resizing in which multiple threads can help transfer bins.

The old Java 7 segmented-lock implementation is not how modern Java ConcurrentHashMap works.

### 4. Practical example

Unsafe shared update:

```java
Map<String, Integer> counts = new HashMap<>();

counts.put("orders", counts.getOrDefault("orders", 0) + 1);
```

Thread-safe alternative:

```java
ConcurrentHashMap<String, Integer> counts =
        new ConcurrentHashMap<>();

counts.merge("orders", 1, Integer::sum);
```

`merge` makes the per-key update atomic.

### Follow-up questions

**Q: Why doesn't ConcurrentHashMap allow null?**

A null value would make it difficult to distinguish between a missing mapping and a mapping explicitly associated with null during concurrent operations.

**Q: Is ConcurrentHashMap completely lock-free?**

No. It uses CAS for some operations, but synchronized blocks are used for contended bin updates.

**Q: Can two threads update different keys concurrently?**

Generally yes, especially when they map to different bins. Contention can still occur in some circumstances.

**Q: Is size() always an exact snapshot during concurrent updates?**

It is a useful aggregate estimate, but it should not be treated as an atomic snapshot of all concurrent activity.

</details>

<details>
<summary><strong>Q3. Explain the internal working of HashMap in Java.</strong></summary>

### 1. Naive explanation

HashMap stores data as key-value pairs.

When you insert a key, Java calculates a hash to determine where the value should be stored.

If two keys point to the same bucket, HashMap handles the collision.

### 2. Interview-ready answer

HashMap uses an internal array of buckets.

When inserting an entry:

1. It calculates the key's hash.
2. It spreads the hash bits.
3. It calculates the bucket index.
4. It checks whether the bucket is empty.
5. If occupied, it compares keys using hash and equals.
6. It updates an existing value or adds a new entry.

Collisions are handled using linked lists and, when treeification conditions are met, balanced tree bins.

Average lookup and insertion complexity is O(1), assuming a reasonable hash distribution.

### 3. Deep technical understanding

For a capacity that is a power of two, the bucket index is calculated using:

```java
index = (capacity - 1) & hash;
```

Java spreads hash bits approximately using:

```java
h ^ (h >>> 16)
```

This helps distribute high-order bits into lower-order positions.

Important concepts:

- Default initial capacity: 16.
- Default load factor: 0.75.
- Resize threshold: capacity multiplied by load factor.
- Treeification threshold: 8 entries in a bin, subject to additional conditions.
- Minimum table capacity for treeification: 64.
- Untreeification threshold: implementation-defined threshold commonly 6.

These are OpenJDK implementation details, not general Map interface guarantees.

### 4. Practical example

```java
Map<String, Integer> scores = new HashMap<>();

scores.put("Java", 95);
scores.put("Python", 90);

System.out.println(scores.get("Java"));
```

Conceptual flow:

```text
put("Java", 95)
       |
       v
  Calculate hash
       |
       v
 Calculate bucket
       |
       v
 Check existing entries
       |
       v
 Insert or update
```

### Follow-up questions

**Q: What happens when two keys have the same hash code?**

HashMap handles the collision inside the same bucket. It uses equals() to determine whether the keys are equal.

**Q: What happens when the load factor threshold is exceeded?**

The table generally resizes, redistributing entries into the new bucket array.

**Q: Why should a HashMap key be immutable?**

Changing fields involved in hashCode or equals after insertion can make the entry unreachable through normal lookup.

**Q: Can HashMap use a custom object as a key?**

Yes, but the class should correctly implement equals() and hashCode().

</details>

<details>
<summary><strong>Q4. What is the difference between fail-fast and fail-safe iterators?</strong></summary>

### 1. Naive explanation

Suppose one person is reading a list while another person changes its structure.

A fail-fast iterator detects certain structural modifications and may throw ConcurrentModificationException.

Some collections provide iterators that work over a snapshot or tolerate concurrent modifications.

### 2. Interview-ready answer

Fail-fast iterators generally detect structural modifications made outside the iterator after its creation.

ArrayList and HashMap iterators are examples.

They commonly use a modification counter such as modCount and compare it with the iterator's expected modification count.

CopyOnWriteArrayList uses snapshot-style iteration, so changes made after iterator creation are not visible to that iterator.

The term fail-safe is informal rather than an official Java Collections API category.

### 3. Deep technical understanding

Example:

```java
List<String> names = new ArrayList<>(
        List.of("A", "B", "C")
);

for (String name : names) {
    if (name.equals("B")) {
        names.remove(name);
    }
}
```

This can throw ConcurrentModificationException.

Correct approach:

```java
Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {
    if (iterator.next().equals("B")) {
        iterator.remove();
    }
}
```

`Iterator.remove()` performs the removal through the iterator and updates its expected modification count.

### Follow-up questions

**Q: Does fail-fast guarantee that concurrent modification will always be detected?**

No. Fail-fast behavior is best-effort and must not be used as a correctness or thread-safety guarantee.

**Q: How does CopyOnWriteArrayList work?**

It creates a new backing array for modifications. Existing iterators continue using the old snapshot.

**Q: What is the disadvantage of CopyOnWriteArrayList?**

Writes are expensive because they copy the array. It is suitable when reads greatly outnumber writes.

</details>

<details>
<summary><strong>Q5. What is the difference between HashSet and TreeSet?</strong></summary>

### 1. Naive explanation

HashSet stores unique elements without guaranteeing sorted order.

TreeSet stores unique elements in sorted order.

### 2. Interview-ready answer

HashSet is backed by a HashMap and generally offers O(1) average insertion, deletion and lookup.

TreeSet is backed by a balanced search tree, typically a Red-Black tree through TreeMap, and provides O(log n) insertion, deletion and lookup.

TreeSet maintains elements in their natural order or according to a supplied Comparator.

### 3. Deep technical understanding

HashSet uses hashCode() and equals() to identify duplicates.

TreeSet uses compareTo() or Comparator.compare() to determine ordering and uniqueness.

An important detail: TreeSet treats two elements as duplicates when the comparator returns zero, even if equals() returns false.

This can produce surprising behavior if ordering is inconsistent with equals().

### 4. Practical example

```java
Set<Integer> hashSet = new HashSet<>();
hashSet.add(30);
hashSet.add(10);
hashSet.add(20);

Set<Integer> treeSet = new TreeSet<>();
treeSet.add(30);
treeSet.add(10);
treeSet.add(20);

System.out.println(treeSet); // [10, 20, 30]
```

### Follow-up questions

**Q: Can HashSet contain null?**

Yes, it supports one null element.

**Q: Can TreeSet contain null?**

With natural ordering, null is generally not permitted. A custom comparator may define null handling.

**Q: When would you choose TreeSet?**

When sorted iteration, range queries or navigation methods such as floor(), ceiling(), lower() and higher() are required.

</details>

<details>
<summary><strong>Q6. Explain equals() and hashCode(). Why must they be overridden together?</strong></summary>

### 1. Naive explanation

equals() determines whether two objects should be considered logically equal.

hashCode() produces an integer used by hash-based collections to organize objects.

If two objects are equal, they must have the same hash code.

### 2. Interview-ready answer

The equals/hashCode contract requires that equal objects return the same hash code.

Unequal objects may still have the same hash code.

When using an object as a HashMap key or HashSet element, both methods must be implemented consistently.

Otherwise, logically equal objects may be placed in different buckets and collection lookup or duplicate detection may fail.

### 3. Deep technical understanding

The key contract rules:

- equals() is reflexive.
- equals() is symmetric.
- equals() is transitive.
- equals() is consistent.
- Comparing to null returns false.
- Equal objects must have equal hash codes.
- Equal hash codes do not imply equal objects.

Example:

```java
public record CustomerKey(String customerId) {
}
```

A Java record automatically generates equals() and hashCode() based on its components.

For a normal class, implement both methods consistently.

### 4. Practical example

```java
Map<CustomerKey, String> customers = new HashMap<>();

customers.put(new CustomerKey("C100"), "Afsar");

String result =
        customers.get(new CustomerKey("C100"));
```

This works because records implement value-based equality.

### Follow-up questions

**Q: Can two unequal objects have the same hash code?**

Yes. That is a hash collision.

**Q: What happens if hashCode() is overridden but equals() is not?**

Two logically equivalent objects may be stored separately because Object.equals() uses identity equality.

**Q: What happens if equals() is overridden but hashCode() is not?**

Equal objects may have different hash codes, violating the contract and causing incorrect HashMap/HashSet behavior.

**Q: Can mutable objects be HashMap keys?**

Technically yes, but mutating fields used by equals/hashCode after insertion is dangerous.

</details>

<details>
<summary><strong>Q7. What is the difference between Comparable and Comparator?</strong></summary>

### 1. Naive explanation

Comparable defines the natural sorting order of a class.

Comparator defines an external or custom sorting rule.

### 2. Interview-ready answer

Comparable is implemented by the class itself through compareTo().

Comparator is a separate functional interface that defines comparison through compare().

Comparable is useful when a class has a natural ordering. Comparator is useful when different sorting strategies are required.

### 3. Deep technical understanding

The comparison contract should be consistent and transitive.

A comparison result means:

- Negative: first element is smaller.
- Zero: elements are equivalent for ordering.
- Positive: first element is greater.

### 4. Practical example

```java
record Employee(String name, int salary) {}

List<Employee> employees = new ArrayList<>();

employees.add(new Employee("John", 90000));
employees.add(new Employee("Alice", 100000));

employees.sort(
    Comparator.comparingInt(Employee::salary)
              .reversed()
);
```

### Follow-up questions

**Q: Can we have multiple Comparators for one class?**

Yes. For example, sort employees by salary, name or joining date.

**Q: Can Comparator use lambda expressions?**

Yes. Comparator is a functional interface.

**Q: What happens if compare() violates its contract?**

Sorting algorithms may behave unexpectedly or throw an IllegalArgumentException in some situations.

</details>

<details>
<summary><strong>Q8. What is the difference between String, StringBuilder and StringBuffer?</strong></summary>

### 1. Naive explanation

String is immutable.

StringBuilder is mutable and not synchronized.

StringBuffer is mutable and synchronized.

### 2. Interview-ready answer

String objects cannot be modified after creation. Operations that appear to modify a String create another String.

StringBuilder provides mutable character storage and is generally preferred for repeated string concatenation in single-threaded code.

StringBuffer provides synchronized methods and is designed for thread-safe access, although synchronization does not automatically make a multi-step business operation atomic.

### 3. Deep technical understanding

Repeated concatenation:

```java
String result = "";

for (int i = 0; i < 1000; i++) {
    result += i;
}
```

This may create many intermediate String objects.

Better:

```java
StringBuilder builder = new StringBuilder();

for (int i = 0; i < 1000; i++) {
    builder.append(i);
}

String result = builder.toString();
```

The compiler may optimize some concatenations, especially within a single expression, but StringBuilder remains a useful explicit choice for loops.

### Follow-up questions

**Q: Why is String immutable?**

Immutability helps with security, thread safety, caching, hash-code stability and String pool behavior.

**Q: Is StringBuilder thread-safe?**

No.

**Q: Does StringBuffer guarantee atomicity for multiple method calls?**

No. Its individual synchronized methods do not make a sequence of operations atomic.

</details>

<details>
<summary><strong>Q9. What is the difference between == and equals()?</strong></summary>

### 1. Naive explanation

For objects, == checks whether two references point to the same object.

equals() checks logical equality if the class implements it appropriately.

### 2. Interview-ready answer

For primitive types, == compares values.

For object references, == compares identity.

equals() is intended to compare logical equality and can be overridden by a class.

### 3. Deep technical understanding

```java
String a = new String("Java");
String b = new String("Java");

System.out.println(a == b);      // false
System.out.println(a.equals(b)); // true
```

String literals can refer to the same interned String object:

```java
String x = "Java";
String y = "Java";

System.out.println(x == y); // commonly true due to interning
```

Do not rely on reference identity when comparing String values.

### Follow-up questions

**Q: Why can Long values sometimes appear equal using ==?**

The Long.valueOf() implementation caches a range of values, so some boxed values may share object references. The exact cache behavior should not be used for logical comparisons.

**Q: How should wrapper objects be compared?**

Use equals() or safely unbox them after checking for null.

</details>

<details>
<summary><strong>Q10. What is immutability in Java? How do you create an immutable class?</strong></summary>

### 1. Naive explanation

An immutable object cannot change its state after creation.

For example, a String cannot be modified after it is created.

### 2. Interview-ready answer

An immutable class exposes no operations that change its observable state.

Typical design practices include:

- Make the class final when inheritance could compromise immutability.
- Make fields private and final.
- Initialize fields in the constructor.
- Do not provide setters.
- Make defensive copies of mutable input and output objects.

### 3. Deep technical understanding

Example:

```java
public final class Employee {

    private final String name;
    private final List<String> skills;

    public Employee(String name, List<String> skills) {
        this.name = name;
        this.skills = List.copyOf(skills);
    }

    public String name() {
        return name;
    }

    public List<String> skills() {
        return skills;
    }
}
```

`List.copyOf()` produces an unmodifiable list. It is a shallow copy: mutable elements inside the list are not automatically made immutable.

### Follow-up questions

**Q: Why is immutability useful in multithreaded applications?**

Immutable state can be safely shared without coordinating modifications to that state.

**Q: Is final enough to make an object immutable?**

No. A final reference cannot be reassigned, but the referenced object may still be mutable.

**Q: What is defensive copying?**

Copying mutable input or output values so external code cannot mutate the object's internal state.

</details>

<details>
<summary><strong>Q11. What is the difference between checked and unchecked exceptions?</strong></summary>

### 1. Naive explanation

Checked exceptions must be handled or declared by the compiler.

Unchecked exceptions do not require explicit handling.

### 2. Interview-ready answer

Checked exceptions extend Exception but not RuntimeException.

Unchecked exceptions include RuntimeException and its subclasses, as well as Error subclasses.

Checked exceptions represent conditions the caller may reasonably be expected to handle. Unchecked exceptions often indicate programming errors or failures that should propagate without mandatory declaration.

### 3. Deep technical understanding

```java
public void readFile() throws IOException {
    Files.readString(Path.of("data.txt"));
}
```

Unchecked example:

```java
int result = 10 / 0; // ArithmeticException
```

Spring transaction behavior has an important connection: by default, Spring rolls back for unchecked exceptions and Error, but not checked exceptions unless configured otherwise.

### Follow-up questions

**Q: Should all exceptions be unchecked in modern applications?**

Not necessarily. Choose based on API design, recoverability and caller responsibilities.

**Q: What is the difference between Exception and Error?**

Exception represents conditions applications may handle. Error generally represents serious JVM or environment problems.

</details>

<details>
<summary><strong>Q12. Explain Java generics and type erasure.</strong></summary>

### 1. Naive explanation

Generics allow us to write reusable code that works with different types while preserving compile-time type safety.

### 2. Interview-ready answer

Java generics provide parameterized types such as List<String>.

The compiler checks generic type compatibility. Java generally implements generics using type erasure, meaning generic type information is largely removed or transformed during compilation.

### 3. Deep technical understanding

```java
List<String> names = new ArrayList<>();
names.add("Java");
```

The compiler prevents:

```java
names.add(100); // Compilation error
```

Because of type erasure:

- You generally cannot create `new T()`.
- You cannot use primitive types directly as generic type arguments.
- You generally cannot check `instanceof List<String>`.
- Generic type information is not fully available at runtime.

### Follow-up questions

**Q: Why did Java use type erasure?**

Primarily to maintain backward compatibility with pre-generics Java bytecode and libraries.

**Q: What is a bounded generic type?**

Example: `<T extends Number>` restricts T to Number or its subclasses.

**Q: What is a wildcard?**

`?` represents an unknown type. It is useful for flexible APIs.

</details>

<details>
<summary><strong>Q13. Explain PECS in Java generics.</strong></summary>

### 1. Naive explanation

PECS means:

- Producer Extends.
- Consumer Super.

If a generic structure provides values to us, use extends. If we put values into it, use super.

### 2. Interview-ready answer

Use `? extends T` when reading values as T.

Use `? super T` when writing values of T.

### 3. Deep technical understanding

Producer:

```java
static double total(List<? extends Number> values) {
    return values.stream()
            .mapToDouble(Number::doubleValue)
            .sum();
}
```

Consumer:

```java
static void addDefaults(List<? super Integer> values) {
    values.add(10);
    values.add(20);
}
```

With `? extends Number`, adding an arbitrary Number is unsafe because the actual list might be List<Integer>.

With `? super Integer`, inserting Integer values is safe.

### Follow-up questions

**Q: Can we add null to a List<? extends Number>?**

Yes, technically, but null is rarely useful for this purpose.

**Q: Can we read from List<? super Integer>?**

Yes, but the safe compile-time read type is Object.

**Q: Is PECS always necessary?**

No. Use wildcards when they improve API flexibility and readability.

</details>

<details>
<summary><strong>Q14. What is the difference between fail-fast and weakly consistent iteration in concurrent collections?</strong></summary>

### 1. Naive explanation

A normal ArrayList iterator detects some structural modifications.

A ConcurrentHashMap iterator can continue while other threads update the map.

### 2. Interview-ready answer

ConcurrentHashMap iterators are weakly consistent. They can reflect some updates made after iterator creation, may not reflect all concurrent changes, and do not throw ConcurrentModificationException merely because of concurrent modifications.

This behavior differs from snapshot iteration, which uses a fixed copy of the data.

### 3. Deep technical understanding

| Collection | Iteration behavior |
|---|---|
| ArrayList | Fail-fast, best-effort |
| HashMap | Fail-fast, best-effort |
| ConcurrentHashMap | Weakly consistent |
| CopyOnWriteArrayList | Snapshot |

### Follow-up questions

**Q: Does weakly consistent mean thread-safe?**

The collection supports concurrent operations safely, but iteration is not necessarily an atomic snapshot.

**Q: Which collection gives snapshot iteration?**

CopyOnWriteArrayList is a common example.

</details>

<details>
<summary><strong>Q15. What is Optional in Java? Why was it introduced?</strong></summary>

### 1. Naive explanation

Optional represents a value that may or may not be present.

It helps make absence explicit rather than returning null without any indication.

### 2. Interview-ready answer

Optional is a container type that can hold a non-null value or be empty.

It helps express potentially missing return values and provides functional operations such as map(), flatMap(), filter(), orElse() and orElseGet().

It is generally most useful as a return type rather than a field or method parameter.

### 3. Deep technical understanding

```java
Optional<Customer> customer =
        customerRepository.findById(id);

Customer result = customer.orElseThrow(
        () -> new CustomerNotFoundException(id)
);
```

Important methods:

- `isPresent()`
- `ifPresent()`
- `map()`
- `flatMap()`
- `filter()`
- `orElse()`
- `orElseGet()`
- `orElseThrow()`

### Follow-up questions

**Q: Difference between orElse() and orElseGet()?**

orElse() evaluates its argument eagerly. orElseGet() evaluates the supplier only when the Optional is empty.

**Q: Difference between map() and flatMap()?**

map() wraps the returned value in Optional. flatMap() expects a function that already returns Optional and avoids nested Optional structures.

**Q: Should we use Optional for entity fields?**

Usually not. It can complicate serialization, persistence frameworks and object modeling.

</details>

<details>
<summary><strong>Q16. What is the difference between Stream.toList() and Collectors.toList()?</strong></summary>

### 1. Naive explanation

Both collect stream elements into a List.

However, Stream.toList() returns an unmodifiable list, while Collectors.toList() does not guarantee a particular mutability contract.

### 2. Interview-ready answer

`Stream.toList()` was introduced in Java 16 and returns an unmodifiable list.

`Collectors.toList()` returns a List but does not guarantee the implementation type or mutability.

If a mutable list is required, use `Collectors.toCollection(ArrayList::new)`.

### 3. Deep technical understanding

```java
List<Integer> immutable =
        Stream.of(1, 2, 3).toList();

List<Integer> mutable =
        Stream.of(1, 2, 3)
                .collect(Collectors.toCollection(ArrayList::new));
```

This fails:

```java
immutable.add(4); // UnsupportedOperationException
```

### Follow-up questions

**Q: Does Collectors.toList() guarantee ArrayList?**

No. The API does not promise a specific implementation.

**Q: How do you guarantee a mutable ArrayList?**

Use `Collectors.toCollection(ArrayList::new)`.

**Q: Is Stream.toList() the same as List.copyOf()?**

Both produce unmodifiable lists, but their null-handling and implementation details differ. Do not assume they are interchangeable in every case.

</details>

<details>
<summary><strong>Q17. What are Java records?</strong></summary>

### 1. Naive explanation

A record is a concise way to create a class whose primary purpose is to carry data.

Java generates common methods such as constructors, accessors, equals(), hashCode() and toString().

### 2. Interview-ready answer

Records are nominal, shallowly immutable data carriers introduced as a preview in Java 14 and finalized in Java 16.

Their component fields are private and final.

They reduce boilerplate for DTOs and value-oriented models.

### 3. Deep technical understanding

```java
public record CreateTaskRequest(
        String title,
        String description
) {}
```

Records can also have:

- Compact constructors for validation.
- Additional methods.
- Static fields and methods.
- Implemented interfaces.

They cannot extend arbitrary classes because they implicitly extend `java.lang.Record`.

A record containing a mutable List is not deeply immutable.

### Follow-up questions

**Q: Can a record extend another class?**

No.

**Q: Can a record implement an interface?**

Yes.

**Q: Are records good JPA entities?**

Usually not. JPA entities typically require mutable lifecycle state, a no-argument constructor and proxy compatibility. Records are better suited to DTOs and value objects.

</details>

<details>
<summary><strong>Q18. What are sealed classes and interfaces?</strong></summary>

### 1. Naive explanation

A sealed class controls which classes are allowed to extend or implement it.

It allows developers to define a restricted class hierarchy.

### 2. Interview-ready answer

Sealed classes and interfaces were finalized in Java 17.

They use `sealed`, `permits`, `final`, `sealed` or `non-sealed` declarations to control inheritance.

They are useful when a domain has a known and limited set of possible subtypes.

### 3. Deep technical understanding

```java
public sealed interface PaymentResult
        permits Success, Failure {}

public record Success(String transactionId)
        implements PaymentResult {}

public record Failure(String reason)
        implements PaymentResult {}
```

The permitted subclasses must follow the sealed hierarchy rules.

### Follow-up questions

**Q: Difference between sealed and final?**

final prevents further subclassing. sealed permits a controlled set of subclasses.

**Q: What is non-sealed?**

It allows a permitted subtype to reopen inheritance.

**Q: Where are sealed classes useful?**

Domain modeling, payment outcomes, command types and exhaustive pattern matching.

</details>

<details>
<summary><strong>Q19. Explain switch expressions and pattern matching in modern Java.</strong></summary>

### 1. Naive explanation

Modern Java allows switch to return values and pattern matching to reduce repetitive type checks and casts.

### 2. Interview-ready answer

Switch expressions were finalized in Java 14. Pattern matching for instanceof was finalized in Java 16. Pattern matching for switch was finalized in Java 21.

These features improve readability and make type-oriented logic safer.

### 3. Deep technical understanding

Switch expression:

```java
String description = switch (status) {
    case OPEN -> "Task is open";
    case IN_PROGRESS -> "Task is being processed";
    case COMPLETED -> "Task is complete";
};
```

Pattern matching for instanceof:

```java
if (obj instanceof String value) {
    System.out.println(value.toUpperCase());
}
```

Pattern matching for switch:

```java
static String describe(Object value) {
    return switch (value) {
        case Integer i -> "Integer: " + i;
        case String s -> "String: " + s;
        case null -> "Null value";
        default -> "Other type";
    };
}
```

### Follow-up questions

**Q: Why use switch expressions?**

They support value-returning branches and reduce accidental fall-through.

**Q: What is exhaustive matching?**

The compiler can verify that all possible cases are covered for certain closed type hierarchies, including suitable sealed hierarchies.

</details>

<details>
<summary><strong>Q20. What are Java virtual threads?</strong></summary>

### 1. Naive explanation

Traditional Java threads are usually associated with operating-system threads.

Virtual threads are lightweight threads managed by the JVM. They make it practical to run many concurrent tasks, especially blocking I/O tasks.

### 2. Interview-ready answer

Virtual threads became final in Java 21.

They are lightweight threads scheduled by the Java runtime and are particularly useful for applications that handle many concurrent I/O-bound requests.

They do not make CPU-intensive operations faster and do not eliminate the need for connection pools, rate limits or downstream capacity management.

### 3. Deep technical understanding

```java
try (var executor =
        Executors.newVirtualThreadPerTaskExecutor()) {

    Future<String> result =
            executor.submit(() -> callRemoteService());

    System.out.println(result.get());
}
```

Important considerations:

- A virtual thread can be suspended during supported blocking operations.
- The JVM schedules virtual threads onto carrier platform threads.
- Avoid using virtual threads as a reason to remove all resource limits.
- Database connections and external service capacity remain finite.
- Java 21 pinning behavior requires awareness of synchronized blocks and native operations. Pinning behavior has evolved in later JDK releases.

### Follow-up questions

**Q: Are virtual threads faster than platform threads?**

Not inherently. They reduce the cost of managing large numbers of concurrent blocking tasks.

**Q: Should CPU-bound work use virtual threads?**

Virtual threads do not improve CPU throughput. A bounded platform-thread executor is often appropriate for CPU-bound workloads.

**Q: Do virtual threads eliminate thread pools?**

They can eliminate the need for pooling threads merely to limit thread creation, but resource-specific limits are still necessary.

</details>

<details>
<summary><strong>Q21. Explain the difference between synchronized and Lock.</strong></summary>

### 1. Naive explanation

Both help protect shared data from concurrent access.

synchronized is built into the Java language. Lock provides more advanced locking controls.

### 2. Interview-ready answer

synchronized provides intrinsic monitor locking with automatic release when the synchronized block or method exits.

ReentrantLock provides explicit lock/unlock operations and additional features such as timed acquisition, interruptible acquisition and optional fairness.

### 3. Deep technical understanding

synchronized:

```java
synchronized (lockObject) {
    balance += 100;
}
```

ReentrantLock:

```java
private final Lock lock = new ReentrantLock();

public void deposit(int amount) {
    lock.lock();
    try {
        balance += amount;
    } finally {
        lock.unlock();
    }
}
```

Always release explicit locks in finally.

### Follow-up questions

**Q: What is reentrancy?**

A thread holding a reentrant lock can acquire it again without deadlocking itself.

**Q: What is a fair lock?**

A fair lock attempts to grant access in waiting order, with possible throughput costs.

**Q: Does synchronized guarantee fairness?**

No.

</details>

<details>
<summary><strong>Q22. Explain volatile in Java.</strong></summary>

### 1. Naive explanation

volatile ensures that changes to a variable are visible to other threads under the Java Memory Model.

### 2. Interview-ready answer

A volatile write happens-before subsequent reads of the same variable that observe that write.

It provides visibility and ordering guarantees, but does not make compound operations such as increment atomic.

### 3. Deep technical understanding

```java
private volatile boolean running = true;

public void stop() {
    running = false;
}

public void run() {
    while (running) {
        // work
    }
}
```

This is suitable for a simple visibility flag.

But this is not atomic:

```java
volatile int count = 0;
count++;
```

Use AtomicInteger or synchronization for atomic increments.

### Follow-up questions

**Q: Does volatile make an object thread-safe?**

No. It applies visibility and ordering guarantees to the variable, not automatic synchronization of the object's entire state.

**Q: Difference between volatile and synchronized?**

volatile provides visibility and ordering. synchronized also provides mutual exclusion.

</details>

<details>
<summary><strong>Q23. What is the Java Memory Model?</strong></summary>

### 1. Naive explanation

The Java Memory Model defines how threads interact through shared memory and what values one thread is guaranteed to see when another thread updates data.

### 2. Interview-ready answer

The Java Memory Model specifies visibility, ordering and happens-before relationships between actions in different threads.

It helps developers reason about correctness without relying on assumptions about CPU caches or compiler optimizations.

### 3. Deep technical understanding

Important happens-before relationships include:

- A monitor unlock happens-before a subsequent lock on the same monitor.
- A volatile write happens-before a subsequent read of that variable.
- Thread.start() happens-before actions in the started thread.
- Actions in a thread happen-before another thread successfully returns from join().
- Properly constructed final fields have special initialization-safety guarantees.

### Follow-up questions

**Q: What is a data race?**

Two threads access the same variable concurrently, at least one access is a write, and there is no sufficient ordering or synchronization.

**Q: What is happens-before?**

A partial ordering relationship that guarantees visibility and ordering of actions.

</details>

<details>
<summary><strong>Q24. What are AtomicInteger and CAS?</strong></summary>

### 1. Naive explanation

AtomicInteger lets multiple threads update an integer safely without using a traditional synchronized block.

### 2. Interview-ready answer

AtomicInteger provides atomic operations using compare-and-set mechanisms.

CAS compares the current value with an expected value and updates it only if they match.

### 3. Deep technical understanding

```java
AtomicInteger counter = new AtomicInteger();

counter.incrementAndGet();
```

Conceptually:

1. Read the current value.
2. Calculate the next value.
3. Attempt compare-and-set.
4. If another thread changed it, retry.

CAS is useful for non-blocking algorithms but can suffer from contention and retry overhead.

The ABA problem occurs when a value changes from A to B and back to A, making a simple comparison unable to detect the intermediate change. Specialized stamped references can help address this.

### Follow-up questions

**Q: Is AtomicInteger always faster than synchronized?**

No. Performance depends on contention, workload and implementation.

**Q: What is the ABA problem?**

A value appears unchanged even though it changed in between.

</details>

<details>
<summary><strong>Q25. Explain ExecutorService and ThreadPoolExecutor.</strong></summary>

### 1. Naive explanation

Creating a new thread for every task can be expensive.

A thread pool reuses worker threads to execute submitted tasks.

### 2. Interview-ready answer

ExecutorService separates task submission from thread management.

ThreadPoolExecutor provides configurable core and maximum pool sizes, a work queue, keep-alive time and a rejection policy.

It helps control concurrency and resource usage.

### 3. Deep technical understanding

```java
ExecutorService executor =
        new ThreadPoolExecutor(
                10,
                50,
                60,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(500),
                new ThreadPoolExecutor.CallerRunsPolicy()
        );
```

Important behavior:

1. If fewer than corePoolSize workers exist, create workers.
2. Otherwise, try to enqueue the task.
3. If the queue is full and the pool is below maximumPoolSize, create another worker.
4. If both capacity limits are exhausted, invoke the rejection policy.

An unbounded queue can prevent the pool from growing beyond corePoolSize and can allow memory usage to grow without control.

### Follow-up questions

**Q: What is the difference between corePoolSize and maximumPoolSize?**

Core size is the normal worker baseline. Maximum size is the upper worker limit when queueing cannot accept more tasks.

**Q: Why avoid unbounded queues in production?**

They can accumulate unlimited work, causing memory pressure and excessive latency.

**Q: What are rejection policies?**

AbortPolicy, CallerRunsPolicy, DiscardPolicy and DiscardOldestPolicy are built-in options.

</details>

<details>
<summary><strong>Q26. Explain CompletableFuture.</strong></summary>

### 1. Naive explanation

CompletableFuture represents a result that may become available in the future.

It lets us compose asynchronous operations.

### 2. Interview-ready answer

CompletableFuture supports asynchronous execution, composition, combination and exception handling.

It provides methods such as supplyAsync(), thenApply(), thenCompose(), thenCombine() and exceptionally().

### 3. Deep technical understanding

```java
CompletableFuture<Customer> customerFuture =
        CompletableFuture.supplyAsync(
                () -> customerService.findCustomer(id),
                executor
        );

CompletableFuture<List<Order>> ordersFuture =
        customerFuture.thenCompose(
                customer -> CompletableFuture.supplyAsync(
                        () -> orderService.findOrders(customer.id()),
                        executor
                )
        );
```

Without an explicit executor, many async methods use the common ForkJoinPool.

For blocking operations, choose an appropriate executor rather than blindly using the common pool.

### Follow-up questions

**Q: Difference between thenApply() and thenCompose()?**

thenApply transforms a result. thenCompose flattens a nested CompletableFuture.

**Q: Difference between thenCombine() and thenCompose()?**

thenCombine combines independent futures. thenCompose chains a dependent asynchronous operation.

**Q: How do you handle exceptions?**

Use exceptionally(), handle() or whenComplete(), depending on whether recovery or observation is needed.

</details>

<details>
<summary><strong>Q27. What is the difference between parallelStream() and stream()?</strong></summary>

### 1. Naive explanation

stream() processes elements sequentially.

parallelStream() divides work across multiple threads.

### 2. Interview-ready answer

A sequential stream normally processes elements in one thread.

A parallel stream uses parallel execution, commonly through the common ForkJoinPool.

Parallel streams can improve throughput for sufficiently large, CPU-intensive, independent operations, but may perform worse for small workloads, blocking I/O or highly contended operations.

### 3. Deep technical understanding

```java
List<Integer> result = numbers.parallelStream()
        .map(value -> value * 2)
        .toList();
```

Consider:

- Splitting and merging overhead.
- Workload size.
- Thread safety of operations.
- Encounter order.
- Shared mutable state.
- Common ForkJoinPool contention.
- Blocking calls.

### Follow-up questions

**Q: Should we use parallel streams for database calls?**

Usually not as a default. Explicit concurrency control and bounded resource usage are safer.

**Q: Is parallelStream always faster?**

No.

**Q: Can parallel streams change output order?**

Some operations preserve encounter order, but unordered operations and certain collectors may not.

</details>

<details>
<summary><strong>Q28. Explain Java annotations and reflection.</strong></summary>

### 1. Naive explanation

Annotations provide metadata about classes, methods and fields.

Reflection allows code to inspect classes and interact with their members at runtime.

### 2. Interview-ready answer

Annotations describe metadata and can be processed at compile time or runtime.

Reflection allows runtime inspection of classes, constructors, methods, fields and annotations.

Spring uses annotations and reflection extensively for dependency injection, configuration, request mapping and bean lifecycle processing.

### 3. Deep technical understanding

```java
Class<?> type = Customer.class;

for (Method method : type.getDeclaredMethods()) {
    System.out.println(method.getName());
}
```

Annotation retention:

- SOURCE: discarded after compilation.
- CLASS: stored in class files but not necessarily available through runtime reflection.
- RUNTIME: available through runtime reflection.

### Follow-up questions

**Q: Why is reflection powerful?**

It enables frameworks to discover and invoke application components dynamically.

**Q: What are the disadvantages?**

It can reduce type safety, complicate debugging and create performance or access-control concerns.

**Q: How does Spring use reflection?**

It inspects bean metadata, constructors, fields, methods and annotations to build and manage the application context.

</details>

<details>
<summary><strong>Q29. What are functional interfaces and lambda expressions?</strong></summary>

### 1. Naive explanation

A functional interface has one abstract method.

A lambda expression provides an implementation of that method concisely.

### 2. Interview-ready answer

Functional interfaces enable functional-style programming in Java.

Common examples include Predicate, Function, Consumer, Supplier and Runnable.

Lambda expressions can be used wherever a compatible functional interface is expected.

### 3. Deep technical understanding

```java
Predicate<Integer> isEven =
        value -> value % 2 == 0;

Function<String, Integer> length =
        String::length;

Consumer<String> logger =
        System.out::println;

Supplier<UUID> idSupplier =
        UUID::randomUUID;
```

Lambdas capture local variables only when those variables are final or effectively final.

### Follow-up questions

**Q: Can a functional interface contain default methods?**

Yes. It can have multiple default and static methods, but only one abstract method.

**Q: What is a method reference?**

A concise way to refer to an existing method or constructor.

**Q: What is effectively final?**

A local variable whose value is never changed after initialization.

</details>

<details>
<summary><strong>Q30. What are the important Java 21 features?</strong></summary>

### 1. Naive explanation

Java 21 introduced several features that improve concurrency, pattern matching, data modeling and application development.

### 2. Interview-ready answer

Important Java 21 features include:

- Virtual threads.
- Pattern matching for switch.
- Record patterns.
- Sequenced Collections.
- Generational ZGC.
- String templates were preview features in Java 21, not a finalized feature.
- Structured concurrency and scoped values were preview features in Java 21.

### 3. Deep technical understanding

**Virtual threads**

Useful for high-concurrency blocking workloads.

**Pattern matching for switch**

Allows type-based switch logic with improved readability.

**Record patterns**

Allow destructuring records in pattern matching.

```java
record Point(int x, int y) {}

static void print(Object value) {
    if (value instanceof Point(int x, int y)) {
        System.out.println(x + ", " + y);
    }
}
```

**Sequenced Collections**

Introduce common methods for collections with a defined encounter order, including:

- getFirst()
- getLast()
- addFirst()
- addLast()
- removeFirst()
- removeLast()
- reversed()

**Generational ZGC**

Adds generational garbage collection support to ZGC.

### Follow-up questions

**Q: Are virtual threads a replacement for reactive programming?**

Not universally. Virtual threads simplify blocking code, while reactive programming remains useful for asynchronous composition, streaming and backpressure.

**Q: What is the difference between Java 17 and Java 21?**

Java 21 adds virtual threads, finalized pattern matching for switch, record patterns, sequenced collections and other runtime/language improvements.

**Q: Which Java 21 feature would you use in a Spring Boot microservice?**

Virtual threads are worth evaluating for high-concurrency I/O-bound services, provided database pools and downstream resources are appropriately limited.

</details>

# Final revision checklist

- [ ] Q1 ArrayList vs LinkedList
- [ ] Q2 HashMap vs ConcurrentHashMap
- [ ] Q3 HashMap internals
- [ ] Q4 Fail-fast vs snapshot-style iteration
- [ ] Q5 HashSet vs TreeSet
- [ ] Q6 equals() and hashCode()
- [ ] Q7 Comparable vs Comparator
- [ ] Q8 String vs StringBuilder vs StringBuffer
- [ ] Q9 == vs equals()
- [ ] Q10 Immutability
- [ ] Q11 Checked vs unchecked exceptions
- [ ] Q12 Generics and type erasure
- [ ] Q13 PECS
- [ ] Q14 Concurrent collection iteration
- [ ] Q15 Optional
- [ ] Q16 Stream.toList() vs Collectors.toList()
- [ ] Q17 Records
- [ ] Q18 Sealed classes
- [ ] Q19 Modern switch and pattern matching
- [ ] Q20 Virtual threads
- [ ] Q21 synchronized vs Lock
- [ ] Q22 volatile
- [ ] Q23 Java Memory Model
- [ ] Q24 AtomicInteger and CAS
- [ ] Q25 ExecutorService and ThreadPoolExecutor
- [ ] Q26 CompletableFuture
- [ ] Q27 Parallel streams
- [ ] Q28 Annotations and reflection
- [ ] Q29 Functional interfaces and lambdas
- [ ] Q30 Java 21 features
