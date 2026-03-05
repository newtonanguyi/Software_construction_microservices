# Software_construction_microservices
# ANGUYI NEWTON S23B23/071

# Microservices in Modern Software Systems

### A Software Construction Perspective

This document explains how microservices are used in modern large-scale systems from the perspective of a **Software Construction** course. It examines how companies apply microservices to achieve modularity, scalability, reliability, and maintainability.

The document discusses:

* How Netflix uses microservices
* Other companies successfully using microservices
* Companies that reduced or moved away from microservices
* Lessons for software construction

---

# Table of Contents

1. Microservices at Netflix
2. Why Netflix Uses Microservices
3. Other Companies Successfully Using Microservices
4. Companies That Reduced or Moved Away from Microservices
5. Comparative Software Construction Insights
6. Conclusion

---

# 1. Microservices at Netflix (Software Construction Perspective)

Netflix is a widely cited example of successful microservice architecture. The platform is built using **hundreds of independent services** that work together to deliver video streaming globally.

---

## 1.1 System Decomposition (Modular Design)

In **Software Construction**, complex systems are broken into smaller, manageable modules.

Netflix achieves this by dividing its platform into many independent microservices, each responsible for a specific function.

Examples include:

* User Account Service
* Recommendation Service
* Playback Service
* Billing Service
* Content Catalog Service

Each microservice acts like an independent module or class within a large-scale distributed system.

**Software Construction Concepts**

* Modularity
* Separation of concerns
* High cohesion

---

## 1.2 Independent Development and Deployment

Software Construction emphasizes that components should be developed and tested independently.

At Netflix:

* Each microservice has its own codebase
* Development teams manage specific services
* Services can be deployed independently

Example:

Updating the **recommendation service** does not affect the **video playback service**.

**Software Construction Concepts**

* Loose coupling
* Maintainability
* Continuous integration

---

## 1.3 API-Based Communication (Interface Design)

In Software Construction, modules interact through clearly defined interfaces.

Netflix microservices communicate through:

* REST APIs
* HTTP requests
* Messaging systems

Instead of direct code dependencies, services communicate through APIs.

Example interaction:

```
Playback Service → User Service API
```

**Software Construction Concepts**

* Interface contracts
* Encapsulation
* Information hiding

---

## 1.4 Scalability Engineering

Large-scale systems must handle millions of users simultaneously.

Netflix traffic varies significantly depending on user activity.

With microservices:

* The **playback service** scales heavily during streaming peaks
* The **billing service** scales less frequently
* The **recommendation service** scales based on user interaction

Each service scales independently based on demand.

**Software Construction Concepts**

* Performance engineering
* Resource management
* Distributed scalability

---

## 1.5 Fault Isolation and Reliability

Good software construction ensures failures in one component do not bring down the entire system.

Netflix achieves **fault isolation**.

Examples:

* If recommendations fail → streaming still works
* If billing fails → users can still watch content
* If one service crashes → the rest of the system continues functioning

**Software Construction Concepts**

* Robustness
* Defensive design
* Fault tolerance

---

## 1.6 Continuous Delivery and DevOps Integration

Modern software construction integrates automated build and deployment processes.

Netflix uses microservices to support:

* Frequent releases
* Automated testing pipelines
* Rolling deployments
* Canary releases

This allows developers to release updates without system downtime.

**Software Construction Concepts**

* Build automation
* Version control
* Release engineering

---

# 2. Why Netflix Uses Microservices

From a Software Construction perspective, Netflix demonstrates several key engineering goals:

* Maintainability
* Scalability
* Evolvability
* Reliability
* Team productivity

A monolithic architecture would be difficult to manage at Netflix’s global scale.

---

# 3. Other Companies Successfully Using Microservices

## 3.1 Uber

### Why Uber Adopted Microservices

Uber initially started with a **monolithic system** when operating in one city. As the company expanded globally, the system became difficult to scale and maintain.

### Microservices Implementation

Uber divided its system into services such as:

* Trip management service
* Passenger service
* Pricing service
* Payment service

These services communicate through an API gateway.

### Results

* Easier feature updates
* Global scalability
* Parallel development by multiple teams

**Software Construction Concepts**

* Modular decomposition
* Distributed architecture
* Scalability

---

## 3.2 Spotify

### Why Spotify Adopted Microservices

Spotify needed to support millions of users across multiple devices and geographic regions.

### Microservices Implementation

Spotify operates with **hundreds of independent services** managed by small teams called **squads**.

Features include:

* Independent service development
* Independent testing and deployment
* Autonomous engineering teams

### Results

* Faster feature releases
* Continuous experimentation
* High platform availability

**Software Construction Concepts**

* Team autonomy
* Continuous delivery
* Fault isolation

---

# 4. Companies That Reduced or Moved Away from Microservices

Microservices are powerful but not always the best architectural choice.

---

## 4.1 Amazon (Partial Rollbacks)

Amazon pioneered service-oriented and microservice architectures.

However, some internal teams later consolidated certain services due to:

* High operational complexity
* Network latency between services
* Increased infrastructure costs

Some systems were redesigned into **larger modular services** instead of many smaller microservices.

**Software Construction Lesson**

Excessive fragmentation can increase system complexity and operational overhead.

---

## 4.2 SoundCloud

SoundCloud transitioned from a **monolithic architecture to microservices** to improve scalability.

However, challenges emerged:

* Too many services
* Complex service dependencies
* Slow development due to coordination requirements
* High operational costs

To address this, SoundCloud introduced **macroservices**, which are larger consolidated services.

**Software Construction Lesson**

Microservice granularity must align with system complexity and team size.

---

# 5. Comparative Software Construction Insights

| Company               | Architecture Outcome     | Key Lesson                     |
| --------------------- | ------------------------ | ------------------------------ |
| Netflix               | Successful microservices | Scalability and reliability    |
| Uber                  | Successful microservices | Global scalability             |
| Spotify               | Successful microservices | Team autonomy                  |
| Amazon (some systems) | Reduced microservices    | Cost and complexity trade-offs |
| SoundCloud            | Partially reverted       | Over-decomposition risks       |

---

# 6. Conclusion


Companies like **Netflix, Uber, and Spotify** demonstrate how microservices support large-scale platforms and enable rapid innovation.

However, cases like **Amazon and SoundCloud** illustrate that excessive decomposition can introduce operational complexity. In such situations, organizations may move toward **modular monoliths or macroservices**.

Therefore, architectural decisions in software construction must balance:

* Modularity
* Maintainability
* Scalability
* System complexity

Selecting the appropriate architecture depends on system requirements, team size, and operational capabilities.
