# Supplier Evidence Access Export Control Platform

## The Problem

Supplier evidence exports can create uncontrolled copies outside the original access boundary. When request, data review, authority approval, delivery, and closure occur in disconnected records, organisations cannot provide a defensible record of what was exported and why.

## The Solution

This service governs evidence exports from request through data review, authority approval, delivery confirmation, and assurance closure. Each transition checks role ownership and lifecycle order, writes an audit event, and atomically persists the complete case.

## Live Demo and Tech Stack

Start the service and visit `http://localhost:64900/health` to confirm readiness. The stack uses Node.js 22, Express 5, ESM JavaScript, atomic JSON persistence, Vitest, and GitHub Actions.

| Layer | Implementation | Responsibility |
| --- | --- | --- |
| HTTP API | Express 5 | Export lifecycle routes and errors |
| Control domain | ESM JavaScript | Role gates, state progression, and audits |
| Persistence | Node file system | Temporary snapshot and atomic rename |
| Verification | Vitest and GitHub Actions | Tests and continuous integration |

## Local Setup and Run Instructions

```bash
git clone https://github.com/kholipha-ahmmad-al-amin/supplier-evidence-access-export-control-platform.git
cd supplier-evidence-access-export-control-platform
npm install
npm test
npm start
```

The service binds to `0.0.0.0:64900` for approved local area network use.

## System Documentation

### System Architecture Diagram
```mermaid
flowchart LR
  Requester[Export Requester] --> API[Express REST API]
  Reviewer[Data Reviewer] --> API
  Authority[Export Authority] --> API
  Operator[Delivery Operator] --> API
  Assurance --> API
  API --> Domain[ExportControlService]
  Domain --> Store[AtomicJsonStore]
  Store --> File[(exports.json)]
```

### Entity-Relationship Diagram
```mermaid
erDiagram
  EXPORT_CASE ||--o{ AUDIT_EVENT : records
  EXPORT_CASE { string id PK string supplier string evidenceReference string exportPurpose string destination string status }
  AUDIT_EVENT { string id PK string type string actorId string occurredAt }
```

### Data Flow Diagram
```mermaid
flowchart TD
  A[Export request] --> B[Data review]
  B --> C[Authority approval]
  C --> D[Delivery confirmation]
  D --> E[Assurance closure]
  E --> F[Atomic case snapshot]
```

### Use Case Diagram
```mermaid
flowchart LR
  Requester --> Request[Request export]
  Reviewer --> Review[Review data]
  Authority --> Approve[Approve export]
  Operator --> Deliver[Confirm delivery]
  Assurance --> Close[Close export case]
```

### Sequence Diagram
```mermaid
sequenceDiagram
  participant R as Requester
  participant V as Reviewer
  participant A as Authority
  participant O as Operator
  participant Q as Assurance
  participant API as API
  participant Store as Atomic Store
  R->>API: Request export
  V->>API: Review data
  A->>API: Approve export
  O->>API: Confirm delivery
  Q->>API: Close case
  API->>Store: Persist audit snapshot
```

## Owner

Created and maintained by Kholipha Ahmmad Al-Amin.

Software Engineer and AI Specialist

Founder and CEO of EquiSaaS BD

Principal Consultant at AR IT Consultancy

Full Stack Developer and SaaS Product Builder

### Official links

Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/

GitHub: https://github.com/kholipha-ahmmad-al-amin

LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin

X: https://x.com/al_amin5519

Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin

Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin

## Ownership

This project was created and is maintained by Kholipha Ahmmad Al-Amin.
