# SaaS vs PaaS vs IaaS Technical & Cost Comparison Framework

An interactive cloud service-model decision-support framework that evaluates **Infrastructure as a Service (IaaS)**, **Platform as a Service (PaaS)**, and **Software as a Service (SaaS)** based on technical suitability and estimated cost.

The system analyzes different industry use cases, calculates weighted technical scores, estimates monthly costs, visualizes the results, and provides a recommended cloud service model.

---

## 📌 Project Overview

Cloud computing provides organizations with different levels of infrastructure and application management.

Choosing between IaaS, PaaS, and SaaS is not simply a matter of selecting the cheapest option. Each service model provides a different balance between:

- Infrastructure control
- Scalability
- Flexibility
- Deployment speed
- Maintenance
- Security control
- Management effort
- Cost

This project provides a structured framework for comparing these factors.

The framework currently evaluates three representative industry scenarios:

1. **Custom Web Application**
2. **Off-the-Shelf CRM**
3. **Custom Network Infrastructure**

For each scenario, the system evaluates IaaS, PaaS, and SaaS and generates a recommendation.

---

# 🎯 Objectives

The main objectives of this project are:

- Understand the differences between IaaS, PaaS, and SaaS.
- Compare cloud service models using measurable technical criteria.
- Assign different weights to criteria based on the selected use case.
- Calculate technical suitability scores.
- Estimate monthly cloud costs.
- Compare technical and financial results.
- Provide interactive visualizations.
- Generate a cloud service-model recommendation.
- Create an extensible framework for future enterprise cloud decisions.

---

# ☁️ Cloud Service Models

## Infrastructure as a Service (IaaS)

IaaS provides fundamental infrastructure resources such as:

- Virtual machines
- Storage
- Networking
- Processing resources
- Operating system environments

### Advantages

- High infrastructure control
- High flexibility
- Custom networking
- Custom operating systems
- Suitable for specialized workloads

### Disadvantages

- Higher management responsibility
- More maintenance
- Greater configuration complexity
- Higher operational overhead

---

## Platform as a Service (PaaS)

PaaS provides a managed application-development and deployment platform.

Developers can focus primarily on application development while the cloud provider manages much of the underlying infrastructure.

### Advantages

- Faster development
- Faster deployment
- Reduced infrastructure management
- High scalability
- Developer-friendly environment

### Disadvantages

- Less infrastructure control than IaaS
- Platform dependency
- Possible vendor lock-in
- Platform-specific restrictions

---

## Software as a Service (SaaS)

SaaS provides complete software applications through the cloud.

The provider manages the application and underlying infrastructure.

### Advantages

- Very low maintenance
- Fast deployment
- Easy accessibility
- Minimal infrastructure management
- Suitable for standard business applications

### Disadvantages

- Limited customization
- Limited infrastructure control
- Provider dependency
- Subscription costs
- Less control over application architecture

---

# 🏗️ Project Architecture

The application follows a modular architecture.

```text
                    USER
                      │
                      ▼
             STREAMLIT INTERFACE
                      │
                      ▼
              USE CASE SELECTION
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
   TECHNICAL DATA             COST DATA
          │                       │
          ▼                       ▼
   SCORING ENGINE            COST ENGINE
          │                       │
          └───────────┬───────────┘
                      ▼
             COMPARISON ENGINE
                      │
                      ▼
             RECOMMENDATION
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
       TABLES                  CHARTS
