# EtPayRent

A full-stack property and rental management platform
designed for the Ethiopian market.

## Overview

EtPayRent provides dedicated digital workspaces for landlords,
tenants and property managers.

The platform brings together property management, tenant
administration, leases, maintenance, notifications and
rental management.

## Product Demonstration

### Landlord Dashboard

![Landlord dashboard](screenshots/landlord-dashboard.png)

The demonstration uses fictional portfolio data to illustrate
property analytics and management workflows.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Backend | Java, Spring Boot |
| Database | PostgreSQL |
| Security | JWT, role-based authorization |
| Infrastructure | Docker, Nginx, Redis |
| Visualization | Recharts |
| API Testing | Postman, Newman |
| Browser Testing | Playwright |
| Backend Testing | JUnit, Mockito |
| Version Control | Git, GitHub |

## Engineering Highlights

- Full-stack application development
- REST API design and integration
- Role-based application workspaces
- Authentication and authorization
- Responsive application interfaces
- Interactive portfolio analytics
- Automated backend and browser testing
- Authentication rate limiting
- Containerized deployment
- Isolated engineering environments

## Project Status

The redesigned application is deployed at https://etpayrent.com.
Development and pilot preparation remain ongoing.

Payment processing remains under development.
Demonstration financial figures do not represent actual
customer transactions.

## My Role

Co-Founder and Lead Developer.

My responsibilities include software development,
system architecture, infrastructure, security engineering,
automated testing and product development.

## Source Code

The application source code is proprietary and maintained
in private repositories.

This repository provides a public-facing engineering
and product portfolio.

## Tenant Workspace

![Tenant dashboard](screenshots/tenant-laptop.png)

The tenant workspace brings together rental information,
lease details, maintenance requests and payment previews.

## Mobile Experience

| Landlord | Tenant |
|---|---|
| ![Landlord mobile](screenshots/landlord-iphone.png) | ![Tenant mobile](screenshots/tenant-iphone.png) |

## System Architecture

```mermaid
flowchart TD
    A[Landlords] --> D[React Frontend]
    B[Tenants] --> D
    C[Property Managers] --> D
    D --> E[Nginx]
    E --> F[Spring Boot REST API]
    F --> G[PostgreSQL]
    F --> H[Redis]
    F --> I[Communication Services]
```

## Engineering Qualification

Validated on November 29, 2026.

| Test Suite | Passed | Failed |
|---|---:|---:|
| Java backend tests | 154 | 0 |
| Postman API assertions | 42 | 0 |
| Authenticated integration | 43 | 0 |
| Authenticated browser tests | 5 | 0 |
| Frontend smoke tests | 17 | 0 |
| Accessibility tests | 4 | 0 |
| **Total checks and assertions** | **265** | **0** |

## Performance Benchmark

Authenticated property retrieval using 100 synthetic
landlords, 500 properties and 5,000 rental units.

| Workers | Requests | Requests/sec | p95 Latency |
|---:|---:|---:|---:|
| 1 | 200 | 62.72 | 28.09 ms |
| 5 | 500 | 134.69 | 80.44 ms |
| 10 | 1000 | 151.27 | 106.11 ms |
| 25 | 1500 | 161.51 | 285.57 ms |
| 50 | 2000 | 165.04 | 558.22 ms |
| 100 | 3000 | 178.83 | 1035.62 ms |

### Results

- 8,200 validated API responses.
- Zero unexpected responses.
- Zero detected property ownership mismatches.
- Peak throughput of 178.83 requests per second.
- The 50-worker stage met the one-second p95 target.
- The 100-worker stage exceeded the latency target.

This isolated benchmark does not establish guaranteed
production capacity.

## Production Deployment

Deployed November 29, 2026.

**Live website:** https://etpayrent.com

- Versioned Docker release images.
- Production database recovery rehearsal.
- Verified database and upload backups.
- Legacy application preservation.
- Redis-backed authentication infrastructure.
- Production demonstration-mode safeguards.
- Post-deployment HTTP and API verification.

## Remaining Engineering Work

- Payment provider integration.
- Production security hardening.
- Communication delivery verification.
- Document authorization validation.
- Operational monitoring and pilot onboarding.

Payment processing is not currently enabled.
Qualification results do not constitute an external
security audit.
