# Kafka

1. The Producer sends a message: The data travels through the CPU registers/caches into the RAM (System Page Cache).
2. **Immediate Acknowledgment:** Kafka does not wait for the data to hit the HDD/SSD.
    - As soon as the data is safely written to the OS Page Cache in RAM,
    - Kafka considers it "written" and tells the producer it's done. This makes producing incredibly fast.
3. **Flushing to Disk (HDD/SSD):** The operating system periodically (or when Kafka requests it) background-flushes
    - this Page Cache memory down into actual log files on the HDD/SSD.
4. **Fast Consumption:** If a consumer is reading messages immediately after they are produced,
    - Kafka reads them straight out of the RAM Page Cache. It doesn't even touch the HDD/SSD!
    - If data in Page Cache if broker is gone - chance of loosing data even after ack to producer
    - Idempotent (enable.idempotent=true) at producer (producer_id & sequence_id on each message)
    - inSync.replicas, replication - fault tolerance
    - Consumer - idempotency, acked
    - Consumer Group - when consumer join - talk with group co-ordinator who decide consumer as leader
    - co-ordinator gives info like partitions, consumers, leader decide which consumer will get what partition
    - rebalance - (consumer join or remove) - request from co-ordinator to leader for rebalance

(1: halt all consumer 2: only halt and rebalance affected consumer)

- co-ordinator checks heart beat (to find consumer join or remove)

## ZERO Copy

1. **Copy 1:** CPU reads data from HDD/SSD into the OS Page Cache (Kernel Space).
2. **Copy 2:** Data is copied from the OS Page Cache into the Application/Kafka memory buffer (User Space).
3. **Copy 3:** Kafka pushes the data back down into the Socket Buffer (Kernel Space).
4. **Copy 4:** Data is copied from the Socket Buffer to the Network Interface Card (NIC/Hardware) to be sent out.

**Kafka says:** "I don't need to modify this message. I am just passing it along. Why bring it into my user-space memory at all?"  
Kafka invokes a specific Linux system call called sendfile (or transferTo in Java NIO).  
This tells the OS to bypass Kafka's software layer completely:

SSD/HDD -> RAM -> Page Cache (Which is part of RAM) -> CPU Cache L1/L2/L3 -> Registers

**Topics creates:** kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic truckevent  kafka-topics.sh --list --zookeeper localhost:2181

```bash
bin/kafka-console-consumer.sh  --bootstrap-server localhost:9092 --topic my_topic  --from-beginning
bin/kafka-console-producer.sh  --broker-list localhost:9092 --topic my_topic   bin/kafka-console-producer.sh  --broker-list localhost:9092 --topic
```

### Key facts to have razor-sharp?

Ordering is only guaranteed within a single partition, never across partitions of the same topic.
A partition is the unit of parallelism — max consumer parallelism within one consumer group = number of partitions.
Replication factor (e.g., 3) determines fault tolerance — survives (RF-1) broker failures without data loss (assuming min.insync.replicas configured correctly, see below).
Kafka stores messages on disk via sequential writes (append-only), which is why it achieves very high throughput despite being disk-based — sequential I/O on spinning disks (and even SSDs) is dramatically faster than random I/O, and the OS page cache does most of the heavy lifting for reads.

### "Why is Kafka so much faster than a traditional message queue like RabbitMQ for high-throughput use cases?"

Several compounding design choices: (1) Sequential disk writes instead of random I/O. (2) Zero-copy data transfer (sendfile() syscall) — data goes from page cache directly to the network socket buffer without copying through user-space/JVM heap. (3) Batching — producers batch messages client-side before sending, consumers fetch in batches too, amortizing network/disk overhead. (4) No per-message broker-side bookkeeping — unlike RabbitMQ which tracks per-message delivery/ack state in a more complex way, Kafka just tracks a simple offset pointer per consumer group — "dumb broker, smart consumer" design philosophy.

acks=all                    # 0 = fire-and-forget, 1 = leader ack only, all/-1 = leader + ALL in-sync replicas ack
retries=Integer.MAX_VALUE   # with enable.idempotence=true, safe to retry infinitely
enable.idempotence=true     # prevents duplicate messages from retries (producer-side dedup via sequence numbers)
max.in.flight.requests.per.connection=5  # max unacked requests per connection (>5 breaks idempotence ordering guarantee pre-3.0! actually idempotent producer handles up to 5 safely)
batch.size=16384            # bytes, batches per partition before sending
linger.ms=5                 # wait up to N ms to fill a batch (throughput vs latency tradeoff)
compression.type=snappy     # or lz4, zstd, gzip - compresses entire batch, not per-message

### "acks=all — does this guarantee zero data loss by itself?

No — it must be paired with min.insync.replicas (a topic/broker config, not producer config). acks=all means "wait for all currently in-sync replicas to ack," but if min.insync.replicas=1 and your ISR (in-sync replica set) has shrunk to just the leader (e.g., followers fell behind/disconnected), acks=all is satisfied by just the leader alone acking — offering no better durability than acks=1. The real durability guarantee requires: acks=all + min.insync.replicas≥2 (with replication factor 3, this tolerates 1 broker failure while still requiring 2 replicas to confirm) + the producer treating a NotEnoughReplicasException as a hard failure, not silently continuing.

### Explain the idempotent producer — how does it prevent duplicates without the application doing anything?
Each producer instance gets a unique Producer ID (PID) assigned by the broker on first connection. Each message sent is tagged with a monotonically increasing sequence number per partition. The broker tracks the last committed sequence number per (PID, partition) — if a retry arrives with a sequence number it's already seen (e.g., the original request succeeded but the ack was lost due to a network blip, causing the producer to retry), the broker recognizes it as a duplicate and discards it without re-appending, while still returning success to the producer. This only de-duplicates producer-retry-caused duplicates within a single producer session — it does NOT provide end-to-end exactly-once across producer restarts or multi-step pipelines (that needs transactions, below).

### Partitioning strategy ?

// Default partitioner (if no key): round-robin-ish (actually "sticky partitioning" since 2.4+)
// With a key: partition = hash(key) % numPartitions  (murmur2 hash)
producer.send(new ProducerRecord<>("orders", customerId, orderEvent)); // same key -> same partition -> ordering preserved per key



