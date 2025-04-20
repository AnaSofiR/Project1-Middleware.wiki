# MOM Middleware Project (ST0263 - 2025-1)  
**Universidad EAFIT** | Tópicos Especiales en Telemática  

---

## Project Description  
This project focuses on designing and implementing a **custom Message-Oriented Middleware (MOM)** that enables asynchronous communication between distributed applications via **queues** and **topics**. Built entirely in **C++** with minimal external dependencies, the middleware emphasizes:  
- **Cluster Architecture**: A full-mesh network of MOM nodes for scalability and fault tolerance.  
- **Flexible APIs**: REST for client interactions and gRPC for inter-node communication.  
- **AWS Deployment**: Cluster and client applications deployed on AWS EC2 instances.  

Inspired by systems like Apache Kafka, the MOM supports features such as message persistence, partitioning, replication, and both *pull* (queues) and *push* (topics) consumption models.  

---

## Team Members  
| **Name**               | **Email**                          | **Contribution**                      |  
|------------------------|------------------------------------|---------------------------------------|  
| Ana Sofía Rodriguez    | asrodriguo@eafit.edu.co            | Creation of the project base, crud of topics and queues, implementation of failover     |  
| Paulina Ceron          | pceronm@eafit.edu.co               | Creation of endpoints for the client, creation of the client and rest and grpc servers    |  
| Juan Diego Lopez       | jdlopez1@eafit.edu.co              | Implementation of automatic discovery between nodes, creation of registration service and client authentication       |  

---

## Key Features  
✅ **Core Functionality**:  
- Create/delete/list queues and topics.  
- Send/receive messages via REST/gRPC.  
- At-least-once and exactly-once delivery guarantees.  

⚙️ **Infrastructure**:  
- Multi-node MOM cluster with auto-recovery.  
- AWS EC2 deployment with load balancing.  

---

## Technical Specifications  
| **Category**       | **Technologies**                                                                 |  
|---------------------|---------------------------------------------------------------------------------|  
| Language            | C++17                                                                           |  
| Libraries           | Boost.Asio (networking), gRPC (inter-node comms), PostgreSQL (metadata storage)     |  
| Protocols           | REST API (HTTPS), gRPC (Protocol Buffers)                                       |  

---

## Repository & Deployment  
- **GitHub Repo**: [ST0263-MOM-2025-1](https://github.com/AnaSofiR/Project1-Middleware/)  
  - Code structure: `/src` (C++ code), `/docs` (technical specifications), `/test` (unit tests).  
  - Contributors: Check `CONTRIBUTORS.md` for detailed commit history.  
- **AWS Deployment**:  
  - MOM Cluster: 3 EC2 instances for testing.  
  - Clients: 2 EC2 instances for testing (IPs shared with professor).  

