# Cloud & DevOps System Design – Senior Architect Interview Handbook

**Target roles:** Senior DevOps Engineer | Cloud Engineer | Cloud Architect | SRE  
**Reference application:** Netflix  
**Level:** Intermediate to Advanced

> **Goal:** Understand how to design systems that are scalable, highly available, fault-tolerant, secure, observable, and cost-efficient. Netflix scenarios below are simplified interview examples, not claims about Netflix's exact internal implementation.

## Table of Contents

1. [Scalability](#1-scalability)
2. [High Availability](#2-high-availability)
3. [Fault Tolerance](#3-fault-tolerance)
4. [Load Balancing](#4-load-balancing)
5. [Content Delivery Network](#5-content-delivery-network-cdn)
6. [Microservices Architecture](#6-microservices-architecture)
7. [API Gateway](#7-api-gateway)
8. [Database Design](#8-database-design-sql-vs-nosql)
9. [Caching](#9-caching)
10. [Message Queues](#10-message-queues)
11. [Distributed Storage](#11-distributed-storage)
12. [Auto Scaling](#12-auto-scaling)
13. [Multi-Region Architecture](#13-multi-region-architecture)
14. [Disaster Recovery](#14-disaster-recovery)
15. [Containers and Orchestration](#15-containerization-and-orchestration)
16. [CI/CD Architecture](#16-cicd-architecture)
17. [Infrastructure as Code](#17-infrastructure-as-code)
18. [Observability and Monitoring](#18-observability-and-monitoring)
19. [Security Architecture](#19-security-architecture)
20. [Resilience Engineering](#20-resilience-engineering)
21. [Database Replication and Sharding](#21-database-replication-and-sharding)
22. [Rate Limiting and Throttling](#22-rate-limiting-and-throttling)
23. [Service Discovery](#23-service-discovery)
24. [Event-Driven Architecture](#24-event-driven-architecture)
25. [Cost Optimization](#25-cost-optimization)
26. [Interview Priority](#interview-priority)
27. [How to Approach a System Design Interview](#how-to-approach-a-system-design-interview)

---

## 1. Scalability

**Introduction:** Scalability is the ability of a system to handle increasing workload by adding resources without unacceptable performance degradation.  
**Netflix scenario:** When millions of users stream during peak hours, the platform adds application capacity to handle more concurrent requests.  
**Advantages:** Handles growth, improves performance, and reduces overload risk.  
**Use cases:** Video streaming, e-commerce sales, banking applications, and social media.

## 2. High Availability

**Introduction:** High availability keeps an application accessible despite failures in individual infrastructure components.  
**Netflix scenario:** If an application instance or Availability Zone fails, traffic is routed to healthy instances in other zones.  
**Advantages:** Reduces downtime, improves reliability, and supports business continuity.  
**Use cases:** Streaming platforms, banking, healthcare, and payment gateways.

## 3. Fault Tolerance

**Introduction:** Fault tolerance allows a system to continue providing its critical functions when one or more components fail.  
**Netflix scenario:** If one service instance crashes, other healthy instances continue handling requests instead of taking down the entire platform.  
**Advantages:** Avoids single points of failure and limits the impact of component failures.  
**Use cases:** Distributed applications, payment systems, cloud infrastructure, and mission-critical services.

## 4. Load Balancing

**Introduction:** A load balancer distributes incoming requests across multiple backend targets to avoid overloading one server.  
**Netflix scenario:** User requests are distributed across healthy application instances rather than being sent to one server.  
**Advantages:** Improves availability, performance, and resource utilization.  
**Use cases:** AWS ALB/NLB, NGINX, Kubernetes Ingress, and web applications.

## 5. Content Delivery Network (CDN)

**Introduction:** A CDN caches and delivers content from geographically distributed edge locations closer to users.  
**Netflix scenario:** Netflix Open Connect places popular video content closer to viewers, reducing latency and repeated traffic to central infrastructure.  
**Advantages:** Faster content delivery, lower origin load, and better viewer experience.  
**Use cases:** Netflix, YouTube, e-commerce images, software downloads, and websites.

## 6. Microservices Architecture

**Introduction:** Microservices split an application into smaller, independently deployable services that communicate through APIs or messaging.  
**Netflix scenario:** Authentication, recommendations, payments, search, and other capabilities can be designed as separate services.  
**Advantages:** Independent scaling, isolated deployments, and technology flexibility.  
**Use cases:** Streaming platforms, ride-sharing, banking, and enterprise SaaS.

## 7. API Gateway

**Introduction:** An API Gateway is a managed entry point that routes client requests to backend services and can apply authentication, throttling, and other policies.  
**Netflix scenario:** A request for movie recommendations is routed to the recommendation service after the gateway applies the required access checks.  
**Advantages:** Centralized routing, authentication, rate limiting, and API management.  
**Use cases:** Amazon API Gateway, Kong, NGINX, and microservices platforms.

## 8. Database Design: SQL vs NoSQL

**Introduction:** Database design selects data models and storage technologies based on query patterns, consistency, availability, and scale.  
**Netflix scenario:** A streaming platform might use relational storage for transactional records and distributed NoSQL storage for high-volume activity or catalog access patterns.  
**Advantages:** Better data organization, query performance, and scalability when matched to workload needs.  
**Use cases:** Amazon RDS, Aurora, DynamoDB, Cassandra, and MongoDB.

## 9. Caching

**Introduction:** Caching stores frequently requested data in a faster layer so applications do not repeatedly query the primary data store.  
**Netflix scenario:** Frequently accessed title metadata or catalog information can be cached to reduce database load and response time.  
**Advantages:** Lower latency, reduced database load, and improved throughput.  
**Use cases:** Redis, Amazon ElastiCache, Memcached, and CDN caches.

## 10. Message Queues

**Introduction:** Message queues enable asynchronous communication so producers and consumers do not need to process work at the same time.  
**Netflix scenario:** Viewing activity can be sent as an event and processed later by analytics and recommendation systems.  
**Advantages:** Loose coupling, traffic buffering, and improved failure isolation.  
**Use cases:** Amazon SQS, Kafka, RabbitMQ, and Amazon SNS.

## 11. Distributed Storage

**Introduction:** Distributed storage keeps data across multiple systems or locations to support scale, durability, and availability.  
**Netflix scenario:** Video assets, images, subtitles, and related media can be stored in object storage and distributed through delivery infrastructure.  
**Advantages:** Durable storage, scalable capacity, and efficient content delivery.  
**Use cases:** Amazon S3, distributed object stores, HDFS, and cloud backups.

## 12. Auto Scaling

**Introduction:** Auto Scaling automatically adjusts compute capacity based on workload, metrics, or configured schedules.  
**Netflix scenario:** During peak viewing periods, more application instances are added; when demand drops, excess capacity is removed.  
**Advantages:** Handles traffic spikes, improves availability, and controls idle-resource costs.  
**Use cases:** EC2 Auto Scaling, Kubernetes HPA, Karpenter, and ECS Service Auto Scaling.

## 13. Multi-Region Architecture

**Introduction:** Multi-region architecture deploys services across separate geographic cloud regions to improve resilience and serve users globally.  
**Netflix scenario:** Regional infrastructure can serve nearby users, while a recovery strategy helps maintain critical services during a regional outage.  
**Advantages:** Geographic resilience, lower latency for regional users, and stronger disaster recovery options.  
**Use cases:** AWS multi-region systems, global banking, international e-commerce, and SaaS.

## 14. Disaster Recovery

**Introduction:** Disaster Recovery (DR) defines how applications and data are restored after a major failure, with targets such as RTO and RPO.  
**Netflix scenario:** If a region becomes unavailable, recovery procedures bring critical services online in another region using replicated data and prepared infrastructure.  
**Advantages:** Reduces business disruption, protects data, and supports continuity.  
**Use cases:** Backup and Restore, Pilot Light, Warm Standby, and Multi-Site Active-Active.

## 15. Containerization and Orchestration

**Introduction:** Containers package applications and dependencies; orchestration automates their deployment, scaling, networking, and recovery.  
**Netflix scenario:** Backend services can run in containers while an orchestration platform schedules workloads and replaces unhealthy instances.  
**Advantages:** Portability, consistent environments, efficient resource usage, and automated recovery.  
**Use cases:** Docker, Kubernetes, Amazon EKS, ECS, and Helm.

## 16. CI/CD Architecture

**Introduction:** CI/CD automates code integration, testing, security checks, packaging, and application delivery.  
**Netflix scenario:** A change to the recommendation service triggers a pipeline that builds the service, runs tests and scans, and deploys an approved version.  
**Advantages:** Faster releases, repeatability, and fewer manual errors.  
**Use cases:** GitHub Actions, Jenkins, GitLab CI, Argo CD, and AWS CodePipeline.

## 17. Infrastructure as Code (IaC)

**Introduction:** IaC provisions and manages infrastructure through version-controlled configuration rather than manual console changes.  
**Netflix scenario:** Cloud teams define networking, compute, security rules, and storage using reusable infrastructure modules.  
**Advantages:** Repeatability, consistency, faster provisioning, and reviewable changes.  
**Use cases:** Terraform, AWS CloudFormation, Pulumi, and Ansible.

## 18. Observability and Monitoring

**Introduction:** Observability uses metrics, logs, and traces to help engineers understand system behavior and investigate failures.  
**Netflix scenario:** If viewers experience buffering, engineers inspect application latency, errors, network metrics, and distributed traces to locate the bottleneck.  
**Advantages:** Faster troubleshooting, proactive detection, and improved reliability.  
**Use cases:** Prometheus, Grafana, OpenTelemetry, ELK, Loki, and Datadog.

## 19. Security Architecture

**Introduction:** Security architecture protects identities, applications, infrastructure, and data through layered controls.  
**Netflix scenario:** Users authenticate securely, service communication is protected, and infrastructure access is restricted through IAM and network policies.  
**Advantages:** Reduces unauthorized access, limits risk, and supports compliance.  
**Use cases:** AWS IAM, KMS, WAF, Security Groups, Kubernetes NetworkPolicies, and Vault.

## 20. Resilience Engineering

**Introduction:** Resilience engineering helps applications handle transient failures and recover gracefully rather than allowing one failure to cascade.  
**Netflix scenario:** If recommendations are temporarily unavailable, the application can show popular titles or cached results instead of failing the entire home page.  
**Advantages:** Limits failure impact, preserves core functionality, and improves user experience.  
**Use cases:** Circuit breakers, retries with backoff, timeouts, bulkheads, rate limits, and graceful degradation.

## 21. Database Replication and Sharding

**Introduction:** Replication maintains copies of data across database nodes; sharding partitions data across multiple nodes.  
**Netflix scenario:** User activity data may be partitioned by a suitable key, while replicas help distribute read traffic and improve resilience.  
**Advantages:** Higher read capacity, horizontal scale, and improved availability when correctly designed.  
**Use cases:** Aurora replicas, PostgreSQL replication, Cassandra partitioning, and distributed databases.

## 22. Rate Limiting and Throttling

**Introduction:** Rate limiting controls how many requests a client can make within a time window to protect backend services.  
**Netflix scenario:** If a client sends excessive requests to a recommendation API, limits prevent it from consuming capacity needed by other users.  
**Advantages:** Protects resources, reduces abuse, and maintains service stability.  
**Use cases:** API Gateway throttling, Redis-based limits, Kong, and WAF.

## 23. Service Discovery

**Introduction:** Service discovery lets applications find healthy service instances dynamically instead of relying on hardcoded IP addresses.  
**Netflix scenario:** When a new recommendation-service instance starts, other services can resolve its endpoint through a service registry or platform DNS.  
**Advantages:** Supports dynamic scaling, simplifies communication, and reduces manual configuration.  
**Use cases:** Kubernetes DNS, AWS Cloud Map, Consul, and service registries.

## 24. Event-Driven Architecture

**Introduction:** Event-driven architecture lets services react to events asynchronously rather than continuously polling other services.  
**Netflix scenario:** When a viewer finishes a title, a viewing-completed event can trigger analytics processing and recommendation updates.  
**Advantages:** Loose coupling, asynchronous processing, and independent service scaling.  
**Use cases:** Amazon EventBridge, Kafka, SNS, SQS, and serverless applications.

## 25. Cost Optimization

**Introduction:** Cloud cost optimization reduces infrastructure spending while preserving required performance, reliability, and security.  
**Netflix scenario:** A streaming platform can right-size compute, optimize caching and delivery, and remove unused capacity without compromising viewer experience.  
**Advantages:** Lower operating costs, better utilization, and more predictable spending.  
**Use cases:** AWS Cost Explorer, Savings Plans, Spot Instances, S3 Lifecycle Policies, and rightsizing.

---

## Interview Priority

| Priority | Topics | Why they matter |
|---|---|---|
| P1 | Scalability, High Availability, Load Balancing | Core architecture fundamentals |
| P2 | CDN, Caching, Database Design | Performance and data management |
| P3 | Microservices, API Gateway, Messaging | Distributed application design |
| P4 | Auto Scaling, Multi-Region, Disaster Recovery | Cloud resilience |
| P5 | Kubernetes, Docker, CI/CD, Terraform | DevOps implementation |
| P6 | Monitoring, Observability, Security | Production operations |
| P7 | Resilience, Rate Limiting, Cost Optimization | Senior architect decisions |

## How to Approach a System Design Interview

**Question: Design a Netflix-like video streaming platform.**

1. **Requirements:** Identify users, core features, traffic expectations, latency needs, and availability targets.
2. **Architecture:** Draw clients, DNS, CDN, API Gateway, load balancers, services, databases, queues, and object storage.
3. **Scalability:** Explain horizontal scaling, caching, partitioning, and autoscaling triggers.
4. **Availability:** Cover multi-AZ deployment, health checks, redundancy, and failover.
5. **Security:** Explain identity, authorization, encryption, secrets, network controls, and WAF.
6. **Observability:** Define service-level indicators, logs, metrics, traces, dashboards, and alerts.
7. **Disaster Recovery:** Set RTO/RPO targets and explain backups, replication, and regional recovery.
8. **Cost:** Discuss right-sizing, caching, storage lifecycle, and capacity management.

### End-to-End DevOps Delivery Lifecycle

```text
Developer writes code
        |
        v
Git commit -> Push -> GitHub
        |
        v
Pull Request -> Code Review -> Approval
        |
        v
GitHub Actions -> Build -> Test -> Security Scan
        |
        v
Docker Image -> Container Registry
        |
        v
Kubernetes / EKS Deployment
        |
        v
Production Monitoring -> Rollback if required
```

## Final Interview Advice

Do not just list AWS services. For every design decision, explain:

- **Why** is this component needed?
- **How** does traffic or data flow through it?
- **What** happens if it fails?
- **How** does the system scale?
- **How** is it secured and monitored?
- **What** are the cost and operational trade-offs?

**Senior Architect mindset:** Design for failure, scale for demand, secure every layer, observe the system, and optimize cost without compromising reliability.
