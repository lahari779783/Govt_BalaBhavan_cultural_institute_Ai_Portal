<img width="269" height="139" alt="image" src="https://github.com/user-attachments/assets/40189b54-d2bf-46ae-8384-2b5fd04e7417" />BalaBhavan Govt SChool

# AI School Portal Platform

Production-style AI-powered institutional platform focused on backend engineering, retrieval systems, semantic search, and scalable digital infrastructure for educational and cultural institutions.

---

# Project Vision

AI School Portal Platform is designed as a modern institutional infrastructure system that combines:

* Backend Engineering
* Full Stack Development
* Retrieval Systems
* Generative AI Workflows
* Semantic Search
* Async Processing
* Operational Monitoring
* Production Architecture

The platform is intended to support educational and cultural institutions with scalable digital workflows instead of traditional static school websites.

This is NOT a basic CRUD portal.

The goal is to build a production-style platform that demonstrates real-world backend architecture, retrieval engineering, and AI-assisted institutional workflows.

---

# Core Features

## Institutional Management

* Event management
* Gallery and media management
* Notices and announcements
* Teacher workflows
* Student workflows
* Institutional archives

---

## AI-Powered Retrieval

* Semantic event search
* AI-assisted content organization
* Embedding-based retrieval
* Hybrid search pipelines
* Vector indexing workflows

Example queries:

* "show dance events from last year"
* "find drawing workshops"
* "summer camp activities"

---

## Backend Engineering Features

* JWT authentication
* Role-based access control
* Async processing pipelines
* Queue-based workflows
* Background workers
* Structured logging
* Fault-tolerant workflows

---

## Retrieval Engineering

* Embedding generation
* Vector databases
* FAISS/Chroma integration
* BM25 retrieval
* Reciprocal Rank Fusion (RRF)
* Retrieval evaluation system

Metrics:

* Precision@K
* Recall@K
* MRR

---

## Operational Infrastructure

* API health monitoring
* Worker monitoring
* Queue metrics
* Failed job tracking
* Search analytics
* Deployment workflows

---

# System Architecture

```text
Frontend
   ↓
FastAPI Backend
   ↓
Authentication Layer
   ↓
Event Service
Gallery Service
Search Service
AI Service
   ↓
PostgreSQL
   ↓
Redis Queue
   ↓
Background Workers
   ↓
Vector Database
```

---

# Async Workflow Example

```text
Teacher Uploads Event
        ↓
Redis Queue
        ↓
Background Worker
        ↓
AI Summary Generation
        ↓
Embedding Generation
        ↓
Vector Index Update
        ↓
Search Availability
```

---

# Tech Stack

## Backend

* FastAPI
* Python
* SQLAlchemy

---

## Database

* PostgreSQL

---

## Async Infrastructure

* Redis
* Background Workers

---

## Retrieval & AI

* FAISS / Chroma
* Embeddings
* Semantic Search
* Hybrid Retrieval

---

## Frontend

* HTML
* CSS
* JavaScript

---

## DevOps

* Docker
* Docker Compose
* Nginx
* GitHub Actions

---

# Planned Dashboards

## Public Portal

* Home
* Programs
* Events
* Gallery
* Teachers
* Notices
* Contact

---

## Student Dashboard

* Workshop enrollment
* Certificate downloads
* Participation history
* Event access

---

## Teacher Dashboard

* Upload events
* Manage galleries
* Create notices
* Upload media

---

## Admin Dashboard

* User management
* Teacher approvals
* Queue monitoring
* Search analytics
* Retrieval metrics
* System health monitoring

---

# Repository Structure

```text
ai-school-portal-platform/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── auth/
│   │   ├── db/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── core/
│
├── frontend/
│   ├── css/
│   ├── js/
│   └── assets/
│
├── docs/
├── architecture/
├── eval/
├── docker/
└── README.md
```

---

# Engineering Goals

This project focuses on building strong fundamentals in:

* Backend engineering
* Retrieval systems
* Distributed workflows
* AI-assisted infrastructure
* Scalable architecture
* Production-style software development

---

# Future Expansion

* Real-time notifications
* WebSockets
* AI media tagging
* Multi-branch institution support
* Retrieval benchmarking dashboards
* Advanced observability
* Cloud deployment scaling
* Voice-assisted search

---

# Project Status

Current Phase:

* Architecture Setup & Backend Foundation

Upcoming:

* Authentication System
* PostgreSQL Integration
* Event APIs
* Semantic Retrieval Pipeline
* Async Workers
* Deployment Infrastructure

---

# Author

Lahari M
Backend + AI Engineering
Focused on:

* Backend Systems
* Retrieval Engineering
* Generative AI Infrastructure
* Production-Style Software Architecture
