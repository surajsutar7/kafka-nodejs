# Kafka Node.js POC (KRaft Mode)

A production-ready Proof of Concept for a Kafka-based location tracking system using Node.js and **KRaft mode** (Kafka without Zookeeper).

## 🚀 Features
- **Modern Kafka Setup**: Uses KRaft mode for high performance and simpler orchestration.
- **Optimized Networking**: Uses `network_mode: host` for seamless connectivity between Kafka, the UI, and local scripts on Linux.
- **Dynamic Partitioning**: Messages are routed to specific partitions based on location (North -> Partition 0, Others -> Partition 1).
- **Interactive UI**: Includes `kafka-ui` for real-time monitoring of topics, consumers, and messages.
- **Scaling Support**: Designed to demo how multiple consumers in a group share the workload.

---

## 🛠 Prerequisites
- **Node.js**: v12 or higher
- **Docker & Docker Compose**: (Recommended: Docker Compose v2)

---

## 📥 Setup & Installation

1. **Install Dependencies**:
   ```bash
   npm install
   ```

2. **Start Kafka Stack**:
   ```bash
   docker compose up -d
   ```
   *This starts Kafka (localhost:9092) and Kafka UI (localhost:8080).*

3. **Initialize Topic**:
   Run the admin script to create the `rider-updates` topic with 2 partitions:
   ```bash
   node admin.js
   ```

---

## 🧪 How to Test

### 1. Start a Consumer
Open a terminal and start a consumer. Give it a unique group ID:
```bash
node consumer.js group-1
```

### 2. Start the Producer
Open a second terminal and start the interactive producer:
```bash
node producer.js
```

### 3. Send Messages
In the producer terminal, type a name and location separated by a space:
- `tony north` -> Will be sent to **Partition 0**
- `bruce south` -> Will be sent to **Partition 1**

---

## 👥 Scaling Consumers

One of Kafka's most powerful features is **Consumer Groups**. Here is how to test and add more consumers:

### Adding More Consumers
To add a second consumer to the same group, open a **third terminal** and run:
```bash
node consumer.js group-1
```

### How Received Messages are Shared:
Since our topic has **2 partitions**:
1. **With 1 Consumer**: That consumer listens to both Partition 0 and Partition 1.
2. **With 2 Consumers**: Kafka will automatically balance them. One consumer will handle Partition 0, and the other will handle Partition 1.
3. **With 3+ Consumers**: The extra consumers will remain idle because there are only 2 partitions to "own."

### Scaling Tip:
If you want to support more than 2 parallel consumers, you must increase the `numPartitions` in `admin.js` (e.g., set it to 10) and then recreate the topic.

---

## 📊 Monitoring
Visit the Kafka UI at **[http://localhost:8080](http://localhost:8080)** to:
- View all active topics.
- Inspect individual messages in real-time.
- Check Consumer Group "Lag" (how many messages are waiting to be read).

---

## 🔧 Useful Commands

- **Stop everything**: `docker compose down`
- **View Logs**: `docker compose logs -f kafka`
- **Reset Topic**: 
  ```bash
  docker compose exec kafka kafka-topics --bootstrap-server localhost:9092 --delete --topic rider-updates
  node admin.js
  ```
