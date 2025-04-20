# System Architecture

## 1. Overview
### Architecture Description
The system is a **distributed Message-Oriented Middleware (MOM) network** that facilitates communication between multiple clients through **topics and message queues**.

#### Clients and MOM Cluster
- Clients (A, B, C, etc.) communicate with the MOM cluster using a **REST API**.
- Clients can **send and receive messages** via the MOM.

#### MOM Nodes and Internal Communication
- Each MOM node manages **topics and message queues**.
- Two interconnection schemes exist between MOM nodes:
  1. **Ring Topology**:
     - Nodes are connected in a cycle.
     - Each node communicates only with a specific pair of neighboring nodes using **gRPC**.
  2. **Full Mesh Topology**:
     - Each MOM node communicates with all others.
     - Provides **redundancy** and **even message distribution**.

#### Routing and Distribution Mechanisms
- **Topic Model**: Multiple consumers can receive the same published messages.
- **Queue Model**: Messages are processed by a single consumer.

#### Scalability and Reliability
- The **multi-MOM structure** enables **horizontal scalability**.
- **Redundancy** in the mesh architecture improves **fault tolerance**.

---

## 2. High-Level Architecture Diagram
![Diagrama-Telamatica#2 drawio](https://github.com/user-attachments/assets/29f40df0-7b6a-4986-b24e-f11c98a91718)

### Clients (Client A, Client B, ..., Client Z)  
- **External entities** that interact with the MOM cluster.  
- **Communication**: Use **API/REST** to send and receive messages.  

### MOM Cluster  
- A **distributed Message-Oriented Middleware (MOM)** system that manages message exchange.  
- Supports:  
  - **Topics** (publish/subscribe model).  
  - **Message Queues** (point-to-point delivery).  

---
![Diagrama#3 drawio (2)](https://github.com/user-attachments/assets/fef2b0fb-6933-4ca8-8ed3-8c4eb8252183)
![FullMesh-Diagram#2](https://github.com/user-attachments/assets/bcecc5bb-5bc8-4964-a72a-33563deb469f)

### MOM Nodes (MOM1, MOM2, MOM3, ..., MOM#n)  
- Each node manages:  
  - **Topics**:  
    - Publish/subscribe mechanism.  
    - Multiple consumers receive the same message.  
  - **Message Queues**:  
    - Point-to-point exchange.  
    - Each message is processed by **a single consumer**.  
- **Inter-node communication**:  
  - Nodes communicate via **gRPC** for:  
    - Message delivery.  
    - Synchronization.  

### gRPC Communication  
- **Purpose**: Enables **inter-node communication** between MOM instances.  
- **Advantages**:  
  - **Efficient**, low-latency message propagation.  
  - Ensures cluster-wide consistency.  

### API/REST Interface  
- **Function**: Provides a **client-facing interface** to interact with the system.  
- **Role**: Acts as the **entry point** for:  
  - Sending messages to MOM nodes.  
  - Receiving messages from MOM nodes.  

---

## 3. Message Flow  

### How messages are sent and received:  
- Clients send messages via **REST/gRPC APIs** to MOM nodes. Messages are routed to:  
  - **Queues** (point-to-point): Stored until a consumer retrieves them. Only one consumer receives each message.  
    *Example*: Client A sends an order to a "Payment" queue; only one payment service processes it.  
  - **Topics** (pub/sub): Broadcast to all subscribers.  
    *Example*: Client B publishes a "StockUpdate" topic; all subscribed trading apps receive the update.  

### Differences between Queues and Topics:  
| **Queues**                          | **Topics**                          |  
|-------------------------------------|-------------------------------------|  
| Point-to-point (1:1)                | Publish/Subscribe (1:N)            |  
| Messages persist until consumed     | Ephemeral or persisted based on subscriber durability |  
| Supports load balancing (multiple consumers) | Supports broadcasting (multiple subscribers) |  

### Example Scenarios:  
1. **Queue Example**:  
   - Client A sends a message to the "Orders" queue.  
   - Client D (order processor) retrieves and processes it.  
2. **Topic Example**:  
   - Client G publishes a "NewsAlert" topic.  
   - Clients B, E, and Z (subscribed to the topic) receive the alert simultaneously.  

---

## 4. MOM Cluster Design  

### How MOM instances interact:  
- Nodes form a **full-mesh cluster** (as shown in `FullMesh-Diagram#2.png`), enabling direct communication between all MOM instances.  
- **Node-to-node communication**: Uses **gRPC** for high-performance, low-latency interactions (e.g., replicating messages or syncing metadata).  

### Load Balancing:  
- **Queue-based load balancing**: Multiple consumers pull messages from the same queue (e.g., three order processors share the "Orders" queue).  
- **Partitioning**: Topics/queues are split across nodes (e.g., "Topic_East" handled by MOM1, "Topic_West" by MOM2).  
- **Replication**: Messages are duplicated across nodes (e.g., MOM3 mirrors the "Payment" queue to MOM2 for fault tolerance).  

---

## 5. Client Interaction  

### Connection to the MOM cluster:  
- Clients authenticate via **REST API** (OAuth2/JWT) and connect to any node in the cluster.  
- MOM nodes redirect clients to the appropriate partition using **consistent hashing**.  

### Subscription and Consumption:  
- **Queues**:  
  - Clients `poll` (`pull`) or use **long-polling** to retrieve messages.  
- **Topics**:  
  - Clients subscribe via REST, and the MOM cluster `pushes` messages using **WebSockets** or **HTTP/2 streams**.  
  - **Durable Subscriptions**: Offline clients receive missed messages upon reconnection.  

---

## 6. Reliability & Fault Tolerance  

### Failure Handling:  
- **Node Failure**: Traffic rerouted to replicas (e.g., if MOM1 crashes, MOM2 takes over its partitions).  
- **Message Persistence**: Stored in non-volatile storage (e.g., Kafka-like logs) to survive crashes.  

### Delivery Guarantees:  
| **Guarantee**       | **Use Case**                          |  
|----------------------|---------------------------------------|  
| At-least-once        | Default for queues (retries until acknowledged) |  
| Exactly-once         | Enabled via transactional IDs and idempotent producers (e.g., financial transactions) |  
| At-most-once         | Low-priority metrics (no retries)     |  

### Replication Strategies:  
- **Synchronous Replication**: For critical queues (e.g., "Transactions") to ensure zero data loss.  
- **Asynchronous Replication**: For high-throughput topics (e.g., "Logs") to prioritize speed over consistency.  

### Leader Election Mechanism
The MOM system implements a distributed leader election mechanism to ensure coordination within the cluster, especially useful for synchronization, replication and centralized decision making.

**Election Criteria**

- **Join timestamp:** each node records the exact time (timestamp) at which it joins the cluster.

- **Leader election:** the node with the oldest timestamp (i.e., the first to join) is elected as the leader.

- This allows a deterministic election, based on the actual order in which nodes join the system.

**Election Process**

- All nodes maintain a joinTimestamps structure, which maps node addresses to their join time.

- Periodically (every 5 seconds), nodes monitor the status of their peers using gRPC (ping simulation).

- If the current node detects that the previous leader has failed (no response after several attempts), the new leader is recalculated based on the timestamps.

---

## 7. Security Considerations  

### Authentication and Authorization:  
- **Authentication**: Clients authenticate via **REST API** using **JWT tokens** (generated via OAuth2-like flow).  
  - Custom implementation using C++ libraries like `jwt-cpp` for JWT handling.  
  - Credentials (username/password) hashed with **SHA-256** and stored in a secure database.  
- **Authorization**:  
  - Role-Based Access Control (RBAC): Users can only delete queues/topics they created.  
  - Permission checks embedded in API endpoints (e.g., `/delete-queue` validates user ownership).  

### Data Encryption:  
- **Transport Encryption**:  
  - **TLS/SSL** for REST/gRPC communication (using `OpenSSL` in C++).  
  - Certificates managed via AWS ACM for deployed instances.  
- **Message Encryption (Optional)**:  
  - AES-256 encryption for sensitive message payloads (using `Crypto++` library).  
  - Encryption keys stored in AWS Secrets Manager.  

---

## 8. Technologies Used  

### Core Technologies:  
- **Programming Language**: C++17 (ISO/IEC 14882:2017).  
- **Libraries**:  
  - **gRPC**: For MOM-MOM cluster communication (using Protocol Buffers for message serialization).  
  - **Boost.Asio**: Asynchronous I/O operations and network management.  
  - **SQLite**: Lightweight database for metadata (queue/topic ownership, user credentials).  
- **Build Tools**:  
  - **CMake**: Cross-platform build system.  
  - **Conan**: Dependency management.  

### Infrastructure:  
- **AWS EC2**: Deployment of MOM cluster nodes and client VMs.  
- **Git/GitHub**: Version control and collaboration.  

---

## 9. Future Improvements  

### Optimizations:  
- **Performance**:  
  - Implement **zero-copy messaging** to reduce memory overhead.  
  - Add **compression** (e.g., LZ4) for large payloads.  
- **Scalability**:  
  - Dynamic partitioning based on load metrics (e.g., split a topic into sub-topics when traffic spikes).  

### Reliability:  
- **Quorum-Based Replication**: Ensure data consistency across nodes during partitions.  

