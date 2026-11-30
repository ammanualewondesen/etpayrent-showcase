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

The application is under active development and engineering
qualification.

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

## Engineering Validation

| Qualification Area | Status |
|---|---|
| Public page rendering | Passed |
| Browser authentication | Passed |
| Dashboard route protection | Passed |
| API authentication enforcement | Passed |
| Responsive layout tests | Passed |
| Frontend regression suite | 25 of 26 passed |
| Homepage accessibility | Contrast improvements outstanding |

Testing was performed in an isolated qualification environment.

## Development Roadmap

- Complete payment provider integration.
- Expand automated regression testing.
- Resolve remaining accessibility findings.
- Prepare controlled pilot deployment.
- Expand operational monitoring.
