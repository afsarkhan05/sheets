# 21 — Kotak Mahindra Bank: Java Backend Interview Questions

**Filename:** `21-kotak-mahindra-java-backend.md`

**Coverage:** 7 main interview topics, including coding, Kafka, LLD, project discussion, and practical implementation.

---

## Q1. You have travel dates and three ticket types: 1-day, 7-day, and 30-day passes, each with a different price. Find the minimum cost to cover every travel date.

<details>
<summary>Q1. Minimum-cost travel passes using Dynamic Programming</summary>

### 1. Interview-ready answer

This is a dynamic programming problem.

We are given:
- A sorted list of travel days.
- A 1-day ticket with cost `cost1`.
- A 7-day ticket with cost `cost7`.
- A 30-day ticket with cost `cost30`.

We need to find the minimum total ticket cost that covers every travel date.

A ticket purchased on day `d` covers days from `d` through `d + duration - 1`, inclusive.

The key observation is that an optimal solution can be constructed by considering the last travel date and the ticket that covers it.

### 2. Simple explanation

Suppose we travel on:

```text
Days: 1, 4, 6, 7, 20
```

Ticket prices:

```text
1-day  = $2
7-day  = $7
30-day = $15
```

Possible choices:
- Buy individual tickets.
- Buy a 7-day pass to cover several trips.
- Buy a 30-day pass to cover all trips.

We compare the total cost of different choices rather than greedily choosing the cheapest ticket for the next day.

### 3. Dynamic programming solution

Define:

`dp[i]` = minimum cost to cover the first `i` travel dates.

For each travel date, consider buying each of the three ticket types.

For a ticket of duration `d`, find the first travel date that it covers. The DP transition is:

```text
dp[i] = min(
    dp[firstDayIndexFor1Day]  + cost1,
    dp[firstDayIndexFor7Days] + cost7,
    dp[firstDayIndexFor30Days] + cost30
)
```

Here, the index represents how many earlier travel dates are already covered.

**Java 21 implementation:**

```java
import java.util.Arrays;

public class TravelPass {

    public static int minCost(
            int[] days,
            int[] costs) {

        int n = days.length;

        int[] dp = new int[n + 1];

        for (int i = 1; i <= n; i++) {

            int currentDay = days[i - 1];

            int j1 = i - 1;
            int j7 = i - 1;
            int j30 = i - 1;

            while (j1 > 0 &&
                    days[j1 - 1] >= currentDay) {
                j1--;
            }

            while (j7 > 0 &&
                    days[j7 - 1] >= currentDay - 6) {
                j7--;
            }

            while (j30 > 0 &&
                    days[j30 - 1] >= currentDay - 29) {
                j30--;
            }

            dp[i] = Math.min(
                dp[i - 1] + costs[0],
                Math.min(
                    dp[j7] + costs[1],
                    dp[j30] + costs[2]
                )
            );
        }

        return dp[n];
    }

    public static void main(String[] args) {

        int[] days = {1, 4, 6, 7, 20};
        int[] costs = {2, 7, 15};

        System.out.println(minCost(days, costs));
    }
}
```

**Important correction:** For the 1-day ticket, the transition can simply use `dp[i - 1] + costs[0]`. The implementation above does that. The extra `j1` calculation is unnecessary and can be removed.

A cleaner implementation is:

```java
public static int minCost(
        int[] days,
        int[] costs) {

    int n = days.length;
    int[] dp = new int[n + 1];

    for (int i = 1; i <= n; i++) {

        int day = days[i - 1];

        int j7 = i - 1;
        int j30 = i - 1;

        while (j7 > 0 &&
                days[j7 - 1] >= day - 6) {
            j7--;
        }

        while (j30 > 0 &&
                days[j30 - 1] >= day - 29) {
            j30--;
        }

        dp[i] = Math.min(
            dp[i - 1] + costs[0],
            Math.min(
                dp[j7] + costs[1],
                dp[j30] + costs[2]
            )
        );
    }

    return dp[n];
}
```

### 4. Complexity

- Time: O(n × 30) with these bounded backward scans, effectively O(n) for fixed ticket durations.
- Space: O(n).

An alternative uses binary search to locate the first travel date covered by each pass, giving O(n log n).

### 5. Follow-up questions

1. **What if ticket durations are configurable?** Use binary search or a generalized DP transition.
2. **Can you solve this recursively?** Yes. Define the minimum cost from a given travel index, try each pass, and memoize results.
3. **Why not use a greedy approach?** A locally cheapest ticket may not produce the globally cheapest combination.
4. **What if there are thousands of ticket types?** The transition becomes more expensive; optimize using sorted durations, binary search, and appropriate DP techniques.

</details>

---

## Q2. Explain Kafka producers, consumers, partitions, offsets, consumer groups, and rebalancing.

<details>
<summary>Q2. Kafka architecture and consumer-group behavior</summary>

### 1. Interview-ready answer

Kafka is a distributed event-streaming platform.

A producer publishes records to a topic. Topics are divided into partitions, which provide parallelism and ordered logs.

Consumers read records from partitions and maintain offsets to track their progress.

Consumers belonging to the same consumer group share partition assignments. Within one consumer group, a partition is assigned to at most one consumer at a time.

When consumers join, leave, or partitions change, Kafka may trigger a rebalance to redistribute assignments.

### 2. Simple explanation

Imagine a topic with eight partitions:

```text
Topic: orders

P0  P1  P2  P3  P4  P5  P6  P7
```

Four consumers in the same group might receive:

```text
Consumer Group: order-processors

Consumer 1 -> P0, P1
Consumer 2 -> P2, P3
Consumer 3 -> P4, P5
Consumer 4 -> P6, P7
```

If one consumer stops, Kafka redistributes its partitions among the remaining consumers.

### 3. Important concepts

**Producer**

Publishes records to Kafka topics.

```java
kafkaTemplate.send(
    "orders",
    orderId,
    orderEvent
);
```

**Partition**

A partition is an ordered append-only log.

Ordering is guaranteed within a partition, not across all partitions of a topic.

**Offset**

Each record has an offset within its partition.

Example:

```text
Partition 0

Offset 0 -> Order A
Offset 1 -> Order B
Offset 2 -> Order C
Offset 3 -> Order D
```

A consumer group tracks its committed progress using offsets.

**Consumer group**

Multiple consumers cooperate to process a topic.

**Rebalancing**

Kafka redistributes partition assignments when group membership or topic partition configuration changes.

### 4. What happens during rebalancing?

Example:

Initially:

```text
8 partitions
4 consumers

Each consumer gets 2 partitions.
```

Consumer 4 crashes:

```text
3 consumers remain.

Partitions are redistributed.
```

During a rebalance, affected consumers may temporarily stop processing while assignments are changed.

Modern Kafka clients support cooperative rebalancing strategies that can reduce unnecessary partition revocation.

### 5. Senior-level production considerations

- Choose partition keys carefully.
- Use a stable business key when ordering matters.
- Monitor consumer lag.
- Handle duplicate delivery through idempotent processing.
- Commit offsets only after the corresponding processing is safely completed.
- Use bounded retries and dead-letter handling.
- Avoid excessive partition counts without understanding operational overhead.
- Understand the difference between consumer position and committed offset.

**Important:** Kafka's idempotent producer and transactional features do not automatically make an external database update exactly-once. Use an outbox/inbox or idempotent consumer design when integrating Kafka with databases.

### 6. Follow-up questions

1. **You have 20 consumers and 8 partitions. How many can actively consume?** At most eight consumers in that group can actively own partitions; the remaining twelve are idle for that topic.
2. **What happens when partitions increase?** New partitions become available for assignment, but key-based ordering across old and new partitions can change.
3. **How do you avoid duplicate processing?** Idempotent consumers, durable deduplication, and careful offset management.
4. **What is consumer lag?** The difference between the latest available offset and the consumer group's committed progress, interpreted per partition.

</details>

---

## Q3. How do you design classes with clear responsibilities and make the design extensible without breaking existing callers?

<details>
<summary>Q3. Low-Level Design: extensibility and backward compatibility</summary>

### 1. Interview-ready answer

I would begin by identifying the domain responsibilities and separating them into cohesive classes.

I would avoid placing business rules, persistence, orchestration, and external integrations into one class.

For extensibility, I would:
- Program to interfaces.
- Use composition over inheritance where appropriate.
- Apply SOLID principles.
- Encapsulate changing behavior behind interfaces.
- Preserve existing public contracts.
- Add tests that verify existing behavior.

I would introduce abstractions only where there is a genuine variation or expected extension point.

### 2. Simple explanation

Suppose we are designing a payment system.

A poor design:

```java
public class PaymentService {

    public void pay(String type) {

        if (type.equals("CARD")) {
            // Card payment
        } else if (type.equals("UPI")) {
            // UPI payment
        } else if (type.equals("BANK")) {
            // Bank transfer
        }
    }
}
```

Every new payment method requires changing the existing service.

A better design separates payment behavior.

### 3. Java 21 implementation

```java
public interface PaymentMethod {

    PaymentResult pay(
        PaymentRequest request
    );
}
```

Implementations:

```java
public class CardPayment
        implements PaymentMethod {

    @Override
    public PaymentResult pay(
            PaymentRequest request) {

        return new PaymentResult("CARD");
    }
}
```

```java
public class UpiPayment
        implements PaymentMethod {

    @Override
    public PaymentResult pay(
            PaymentRequest request) {

        return new PaymentResult("UPI");
    }
}
```

Service:

```java
public class PaymentService {

    private final Map<String, PaymentMethod> methods;

    public PaymentService(
            Map<String, PaymentMethod> methods) {
        this.methods = Map.copyOf(methods);
    }

    public PaymentResult pay(
            String type,
            PaymentRequest request) {

        PaymentMethod method = methods.get(type);

        if (method == null) {
            throw new IllegalArgumentException(
                "Unsupported payment method"
            );
        }

        return method.pay(request);
    }
}
```

In Spring Boot, these implementations can be registered as beans and injected through a registry or qualified collection.

### 4. Relevant design principles

| Principle | Application |
|---|---|
| SRP | One class should have a focused responsibility |
| OCP | Add new behavior without repeatedly modifying stable code |
| LSP | Subtypes must preserve expected behavior |
| ISP | Keep interfaces focused |
| DIP | High-level logic depends on abstractions |
| Composition | Combine smaller components instead of deep inheritance |

### 5. Backward compatibility

When changing an existing API:

- Avoid removing public methods without a migration plan.
- Preserve method semantics.
- Prefer additive changes.
- Use overloads or adapters when necessary.
- Consider database and event-schema compatibility.
- Use contract tests to protect existing consumers.

### 6. Follow-up questions

1. **Strategy vs Factory?** Strategy encapsulates interchangeable behavior; Factory encapsulates object creation.
2. **Can too many interfaces be harmful?** Yes. Over-abstraction makes code harder to navigate and maintain.
3. **How do you add a new payment method without changing existing callers?** Register another implementation behind the existing abstraction.
4. **How do you safely change a REST API?** Prefer additive evolution, versioning where necessary, and consumer contract testing.

</details>

---

## Q4. Given a JSON string, count the nested objects. For example, `{{}{}}` gives 2. How would you solve it?

<details>
<summary>Q4. Count JSON objects using parsing rather than string manipulation</summary>

### 1. Interview-ready answer

First, I would clarify whether the input is valid JSON or a simplified brace-based representation.

For actual JSON, I would use a JSON parser rather than manually counting opening braces.

A JSON parser recognizes object boundaries and correctly handles strings, escaped characters, arrays, and nested structures.

For valid JSON, count every `START_OBJECT` token.

### 2. Simple explanation

Consider:

```json
{
  "customer": {
    "address": {}
  },
  "orders": [
    {
      "id": 1
    }
  ]
}
```

There are four JSON objects:

1. Root object.
2. Customer object.
3. Address object.
4. Order object.

The array itself is not a JSON object.

### 3. Java 21 solution using Jackson streaming parser

```java
import com.fasterxml.jackson.core.JsonFactory;
import com.fasterxml.jackson.core.JsonParser;
import com.fasterxml.jackson.core.JsonToken;

public class JsonObjectCounter {

    public static int countObjects(String json)
            throws Exception {

        JsonFactory factory = new JsonFactory();

        int count = 0;

        try (JsonParser parser =
                factory.createParser(json)) {

            JsonToken token;

            while ((token = parser.nextToken()) != null) {

                if (token == JsonToken.START_OBJECT) {
                    count++;
                }
            }
        }

        return count;
    }
}
```

This approach avoids building the entire JSON tree in memory.

### 4. Complexity

- Time: O(n), where n is the JSON input size.
- Additional memory: approximately O(depth) for parser state, rather than storing the full object tree.

### 5. Important clarification about the example

`{{}{}}` is not valid JSON.

If the interviewer literally wants to count balanced brace-based structures, clarify the grammar first. A stack or a depth counter may be sufficient depending on the required validation rules.

Simply counting `{` characters is not a correct general JSON solution because braces can appear inside quoted strings.

### 6. Follow-up questions

1. **Why not use `String.count("{")`?** Braces inside strings are not object delimiters.
2. **What if the JSON is malformed?** The parser reports a parsing exception.
3. **Why use streaming instead of ObjectMapper tree parsing?** Streaming is more memory-efficient for large inputs when only token-level information is required.
4. **How do you count only nested objects, excluding the root?** Count `START_OBJECT` tokens and subtract one when a root object exists.

</details>

---

## Q5. For n up to 10⁹, compute 2ⁿ and repeatedly add its digits until one digit remains. How do you solve this efficiently?

<details>
<summary>Q5. Digital root of 2ⁿ without computing the enormous number</summary>

### 1. Interview-ready answer

Computing \(2^n\) directly is impractical when n can be as large as \(10^9\).

Instead, use the mathematical property of the digital root.

For any positive integer x:

\[
digitalRoot(x)=1+((x-1)\bmod 9)
\]

The digital root depends only on the remainder modulo 9.

Therefore:

\[
digitalRoot(2^n)=1+((2^n-1)\bmod 9)
\]

Powers of 2 modulo 9 repeat every six terms:

```text
2¹ mod 9 = 2
2² mod 9 = 4
2³ mod 9 = 8
2⁴ mod 9 = 7
2⁵ mod 9 = 5
2⁶ mod 9 = 1

Then the cycle repeats.
```

We only need `n % 6`.

### 2. Java 21 solution

```java
public class DigitalRootPower {

    public static int calculate(long n) {

        if (n == 0) {
            return 1;
        }

        int[] cycle = {
            1, 2, 4, 8, 7, 5
        };

        return cycle[(int) (n % 6)];
    }

    public static void main(String[] args) {

        System.out.println(calculate(1)); // 2
        System.out.println(calculate(2)); // 4
        System.out.println(calculate(3)); // 8
        System.out.println(calculate(6)); // 1
        System.out.println(calculate(7)); // 2
    }
}
```

### 3. Why does this work?

The remainder of powers of 2 modulo 9 repeats every six powers because:

\[
2^6=64\equiv1\pmod9
\]

Thus:

\[
2^{n+6}\equiv2^n\pmod9
\]

The answer can be determined from the position in the cycle.

### 4. Complexity

- Time: O(1).
- Space: O(1).

This is significantly more efficient than computing the full integer using BigInteger.

### 5. Follow-up questions

1. **What if the base is 3 instead of 2?** Apply modular arithmetic and identify the repeating cycle modulo 9.
2. **What if n is extremely large and provided as a string?** Compute its remainder modulo the cycle length digit by digit.
3. **Why not use BigInteger?** It can compute large powers, but the result would be unnecessarily enormous when only the digital root is required.
4. **What if n = 0?** \(2^0=1\), so the digital root is 1.

</details>

---

## Q6. Walk through your current project: why was it designed this way, what failed, and what would you redesign?

<details>
<summary>Q6. Project deep dive and architectural decision-making</summary>

### 1. Interview-ready answer

I would explain the project in a structured way:

1. Business problem and requirements.
2. Architecture and major components.
3. Important technology choices.
4. Data flow and integration points.
5. Challenges and failures.
6. Decisions made during troubleshooting.
7. What I would improve today.

The interviewer is evaluating ownership and engineering judgment, not just whether I can describe a diagram.

### 2. Recommended presentation structure

**A. Business context**

Explain:
- What problem did the application solve?
- Who were its users?
- What were the functional and non-functional requirements?

**B. Architecture**

```text
Client
  |
API Gateway / Load Balancer
  |
Spring Boot Services
  |
  +------ PostgreSQL
  |
  +------ Kafka
  |
  +------ Redis
  |
  +------ External APIs
```

Explain why each component exists. Do not add components merely to make the architecture look sophisticated.

**C. Important design decisions**

For every major decision, explain:

- What alternatives did you consider?
- Why did you select this approach?
- What trade-offs did it introduce?
- How did you validate it?

**D. Failures and challenges**

Prepare real examples involving:

- Production incidents.
- Database performance.
- Kafka consumer lag.
- Thread-pool exhaustion.
- Cache inconsistency.
- Deployment failures.
- Data integrity issues.

**E. What would you redesign?**

Demonstrate learning rather than criticizing the original design.

Examples:

- Replace fragile dual writes with a transactional outbox.
- Introduce better observability and distributed tracing.
- Improve database connection-pool sizing.
- Add idempotency to critical operations.
- Reduce coupling between services.
- Improve automated testing and deployment safety.

### 3. Senior-level answer framework

Use this structure:

```text
Context
  |
Problem
  |
Options considered
  |
Decision and trade-offs
  |
Implementation
  |
Result
  |
Lessons learned
```

Use actual measurements only when you can substantiate them.

### 4. Follow-up questions

1. **Why did you choose Kafka instead of synchronous REST?** Explain decoupling, asynchronous processing, throughput, ordering, and operational trade-offs.
2. **What was your biggest production incident?** Explain detection, impact, mitigation, root cause, and prevention.
3. **What would you redesign if starting today?** Identify one meaningful improvement and justify it.
4. **How did you ensure data consistency across services?** Discuss outbox, idempotency, retries, and reconciliation where relevant.
5. **What was your personal contribution?** Clearly separate your decisions and implementation from the team's overall work.

</details>

---

## Q7. Design and implement a music player supporting play, next, previous, repeat-one, and repeat-all. Then refactor the conditional logic using a design pattern.

<details>
<summary>Q7. Music Player LLD — State Pattern vs Strategy Pattern</summary>

### 1. Interview-ready answer

I would model the music player using separate components for:

- Track and playlist management.
- Playback state.
- Playback controls.
- Repeat behavior.

The State pattern is appropriate for encapsulating behavior that changes according to the player's current state.

For example, `play()`, `pause()`, and `stop()` can behave differently depending on whether the player is stopped, playing, or paused.

The Strategy pattern is useful for interchangeable algorithms, such as choosing a repeat policy.

The two patterns solve different problems and can be used together.

### 2. Simple explanation

Think about a music player:

```text
STOPPED
   |
  play()
   v
PLAYING
   |
  pause()
   v
PAUSED
   |
  play()
   v
PLAYING
```

The same operation can behave differently depending on the current state.

That is the central idea of the State pattern.

### 3. Identify the responsibilities

```text
MusicPlayer
  |
  +---- Playlist
  |       |
  |       +---- Track list
  |       +---- Current track index
  |
  +---- PlaybackState
  |       |
  |       +---- PlayingState
  |       +---- PausedState
  |       +---- StoppedState
  |
  +---- RepeatMode
          |
          +---- NONE
          +---- ONE
          +---- ALL
```

### 4. Java implementation — State pattern

State interface:

```java
public interface PlaybackState {

    void play(MusicPlayer player);

    void pause(MusicPlayer player);

    void stop(MusicPlayer player);
}
```

Playing state:

```java
public class PlayingState
        implements PlaybackState {

    @Override
    public void play(MusicPlayer player) {
        System.out.println("Already playing");
    }

    @Override
    public void pause(MusicPlayer player) {
        player.setState(new PausedState());
    }

    @Override
    public void stop(MusicPlayer player) {
        player.setState(new StoppedState());
    }
}
```

Paused state:

```java
public class PausedState
        implements PlaybackState {

    @Override
    public void play(MusicPlayer player) {
        player.setState(new PlayingState());
    }

    @Override
    public void pause(MusicPlayer player) {
        System.out.println("Already paused");
    }

    @Override
    public void stop(MusicPlayer player) {
        player.setState(new StoppedState());
    }
}
```

Stopped state:

```java
public class StoppedState
        implements PlaybackState {

    @Override
    public void play(MusicPlayer player) {
        player.setState(new PlayingState());
    }

    @Override
    public void pause(MusicPlayer player) {
        System.out.println("Cannot pause a stopped player");
    }

    @Override
    public void stop(MusicPlayer player) {
        System.out.println("Already stopped");
    }
}
```

Context:

```java
public class MusicPlayer {

    private PlaybackState state =
            new StoppedState();

    public void setState(PlaybackState state) {
        this.state = state;
    }

    public void play() {
        state.play(this);
    }

    public void pause() {
        state.pause(this);
    }

    public void stop() {
        state.stop(this);
    }
}
```

### 5. Repeat behavior

Repeat mode can be modeled independently:

```java
public enum RepeatMode {
    NONE,
    ONE,
    ALL
}
```

Track navigation:

```java
public class Playlist {

    private final List<String> tracks;

    private int currentIndex = 0;

    private RepeatMode repeatMode =
            RepeatMode.NONE;

    public Playlist(List<String> tracks) {
        this.tracks = List.copyOf(tracks);
    }

    public String current() {
        return tracks.get(currentIndex);
    }

    public String next() {

        if (repeatMode == RepeatMode.ONE) {
            return current();
        }

        if (currentIndex < tracks.size() - 1) {
            currentIndex++;
        } else if (repeatMode == RepeatMode.ALL) {
            currentIndex = 0;
        } else {
            return null;
        }

        return current();
    }

    public String previous() {

        if (repeatMode == RepeatMode.ONE) {
            return current();
        }

        if (currentIndex > 0) {
            currentIndex--;
        } else if (repeatMode == RepeatMode.ALL) {
            currentIndex = tracks.size() - 1;
        }

        return current();
    }

    public void setRepeatMode(RepeatMode mode) {
        this.repeatMode = mode;
    }
}
```

This is a simplified domain model. A complete implementation should also validate empty playlists, define end-of-playlist behavior, and connect navigation to the actual audio engine.

### 6. Why State rather than Strategy?

| State pattern | Strategy pattern |
|---|---|
| Behavior depends on current state | Behavior depends on selected algorithm |
| State transitions are important | Algorithm selection is important |
| State objects can transition the context | Strategies are usually interchangeable |
| Example: Playing, Paused, Stopped | Example: Different pricing or sorting algorithms |

For this music player:

- State handles playback lifecycle.
- Repeat mode can be implemented as an enum or a separate Strategy if repeat policies become complex.

**Important interview lesson:** Do not force a design pattern into a problem just because you know its name. Explain which changing behavior the pattern encapsulates.

### 7. Follow-up questions

1. **Why not use a large switch statement?** It can work initially, but growing state-dependent behavior becomes difficult to maintain and test.
2. **Can State and Strategy be combined?** Yes. State can manage lifecycle transitions while Strategy handles interchangeable algorithms.
3. **How would you add shuffle?** Introduce a navigation policy or strategy.
4. **How would you add a queue?** Separate the playback queue from the playlist and define queue-management operations.
5. **How would you test it?** Test state transitions, repeat modes, playlist boundaries, empty playlists, and invalid operations.

</details>

---

# Integrated interview preparation checklist

| Area | What you should be able to demonstrate |
|---|---|
| DSA | Dynamic programming, recursion, memoization, modular arithmetic |
| Kafka | Partitioning, offsets, consumer groups, rebalancing |
| LLD | SOLID, composition, interfaces, backward compatibility |
| JSON | Parsing, streaming, nested structures |
| Java | BigInteger awareness, collections, complexity analysis |
| Design patterns | State vs Strategy and practical implementation |
| Architecture | Project decisions, trade-offs, failure analysis |

## How this collection fits into our master bank

These are not necessarily seven entirely new unique questions:

- Travel-pass DP expands our existing DSA coverage.
- Kafka expands the existing Kafka and consumer-group questions.
- LLD expands SOLID and design-pattern material.
- JSON parsing adds a focused coding exercise.
- Digital root adds a mathematical coding problem.
- Project deep dive expands architecture and behavioral preparation.
- Music player adds a practical State-pattern implementation exercise.

**Recommended priority:** Practice the travel-pass DP, digital-root problem, JSON parsing, and music-player LLD by writing working Java 21 code. Explain Kafka and project architecture verbally.

**Source note:** The post describes an interview experience for a candidate with under four years of experience. We'll use the technical exercises as additional practice, but our preparation standard remains senior backend engineer / solution architect depth.