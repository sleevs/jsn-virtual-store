# Project: Virtual Store

A distributed e-commerce system backed by a High Availability PostgreSQL cluster.

The project demonstrates how to maintain database availability during failures while preserving transaction integrity and minimizing service disruption.

---


## Architecture Overview

![Project Architecture](docs/imagens/ecommerce_fluxo_da_arquitetura.png)

---

## Problem Statement

The main goal is to demonstrate how a resilient and fault-tolerant e-commerce architecture can maintain business continuity during infrastructure failures and high-traffic events, such as Black Friday.
The project focuses on minimizing transaction failures, preventing data loss, improving system availability, optimizing throughput and latency, and maintaining a reliable customer experience under heavy workloads.
By applying distributed systems principles and high availability strategies, the project explores how to reduce service disruptions, prevent failed customer transactions, and mitigate business risks associated with downtime.

---

## Solution

This project implements a monolithic e-commerce application using Hexagonal Architecture (Ports and Adapters), backed by a High Availability PostgreSQL cluster.

The solution combines application-level transaction management with database infrastructure resilience to maintain critical business operations during infrastructure failures and high-traffic workloads.

The PostgreSQL HA architecture uses Patroni, etcd, and HAProxy to manage database leadership, coordinate automatic failover, and route connections to the active Primary node.

The project focuses on the following engineering objectives:

- **Business Continuity:** Maintain critical e-commerce operations during database failures and infrastructure disruptions.
- **Transaction Reliability:** Protect transactional integrity and minimize failed or duplicated business operations.
- **High Availability:** Reduce database downtime through streaming replication and automatic failover.
- **Performance and Scalability:** Evaluate throughput, latency, and resource utilization under high-concurrency workloads.
- **Customer Experience:** Minimize service disruptions during critical workflows such as checkout, order creation, and payment processing.
- **Operational Resilience:** Evaluate recovery capabilities through controlled failure scenarios, monitoring, and automated testing.

---

## Technology Stack

- Java 21
- Maven
- Spring Boot
- Docker
- Terraform
- PostgreSQL
- OpenTelemetry

---

## Features
The project covers the following e-commerce business domains:
- Product catalog management DOING
- Customer management DOING
- Shopping cart management DOING
- Order management DOING
- Payment processing DOING
- Inventory management DOIGN
- Purchase history DOIGN

---

## Responsibilities

*To be documented.*

---

## Getting Started

### 1. Start the Databases and OpenTelemetry Collector

Docker Compose starts the three PostgreSQL database instances and a shared OpenTelemetry Collector.

```bash
docker compose up -d


```


## Resilience and Fault Tolerance Strategy

- **Checkout During Primary Failure:** Demonstrate automatic failover and evaluate its impact on ongoing transactions.
- **Replication Lag:** Demonstrate how inventory queries can return stale data when replicas are not fully synchronized.
- **Failover During Order Creation:** Demonstrate how interrupted transactions are handled using idempotency mechanisms to prevent duplicate order creation.

---

## Architecture and Technical Decisions

- Hexagonal approach facilitates independent module evolution and provides flexibility for future architectural changes, including migration to a microservices architecture when required by business or scalability needs.
- The infrastructure uses Terraform to provision and manage Docker resources.
- Docker runs the PostgreSQL HA cluster components, while Patroni manages database leadership, replication, and automatic failover.
- etcd acts as the Distributed Configuration Store (DCS), maintaining cluster state and coordinating leader election.
- HAProxy provides a stable database endpoint by routing write connections to the active Primary node.

---

## Observability

Demonstrate how OpenTelemetry is integrated into the application and infrastructure to collect and correlate telemetry data.

**Status:** In Progress

---

## Testing and Failure Scenarios

Document unit tests, integration tests, and automated infrastructure failure scenarios as they are implemented.

### 1. Primary Crash

- **Automated Test:** Stop the primary PostgreSQL node.
- **Expected Evidence:** Successful automatic failover.

### 2. Network Partition

- **Automated Test:** Interrupt communication between cluster nodes.
- **Expected Evidence:** Split-brain prevention and cluster consistency.

### 3. Replica Lag

- **Automated Test:** Introduce replication delays.
- **Expected Evidence:** Replication lag detection and monitoring.

### 4. Disk Failure

- **Automated Test:** Simulate storage unavailability.
- **Expected Evidence:** Operational recovery and failure handling.

### 5. Data Recovery

- **Automated Test:** Restore a database backup.
- **Expected Evidence:** Measured Recovery Point Objective (RPO) and Recovery Time Objective (RTO).

### 6. High Concurrency

- **Automated Test:** Simulate 5,000 concurrent connections.
- **Expected Evidence:** Measured latency, throughput, and database resource utilization.

