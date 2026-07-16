# Specification

Implementation baseline for the current phase. Prefer measurable rules over narrative. Physical DDL and runbooks may live under `04_dev/`; architecture and contracts stay here.

---

## 1. Purpose and Scope

This specification covers:

- …

Out of scope:

- …

## 2. Confirmed Design and Open Assumptions

### 2.1 Confirmed baseline

| Area | Specification |
|---|---|
| Deployment | … |
| Primary store / services | … |
| Key libraries / runtimes | … |
| Configuration | … |
| Consumer interfaces | … |

### 2.2 Items not yet confirmed

- …

## 3. Logical Architecture

<!-- Diagram: img/… -->

### 3.1 Components

| Component | Responsibility | Persistent state |
|---|---|---|
| … | … | … |

### 3.2 Trust and safety boundaries

- …

## 4. Processing / Runtime Flows

### 4.1 Startup and discovery *(or app bootstrap)*

1. …

### 4.2 Canonical record / domain model

| Field | Rule |
|---|---|
| … | … |

### 4.3 Routing, validation, and writes

- …

### 4.4 Failure, reconnect, and gaps

- …

### 4.5 Buffering and crash protection

- …

### 4.6 Reconstruction / derived views *(if applicable)*

- …

## 5. Storage / Persistence Model

### 5.1 Common rules

- …

### 5.2 Required structures

#### `<structure_name>`

| Field | Type / meaning | Constraint |
|---|---|---|
| … | … | … |

### 5.3 Operational tables / state

- …

### 5.4 Views, APIs, and exports

- …

## 6. Configuration and Security

### 6.1 Configuration contract

What lives in version-controlled config vs secrets. Reload/restart behavior.

### 6.2 Security controls

- …

## 7. Deployment and Operations

### 7.1 Topology

- …

### 7.2 Health and observability

| Signal | Meaning | Alert when |
|---|---|---|
| … | … | … |

### 7.3 Backup and recovery

| Metric | Target |
|---|---|
| RPO | … |
| RTO | … |

## 8. Performance, Capacity, and Retention

| Metric | Target | How measured |
|---|---|---|
| … | … | … |

## 9. Test Strategy

### 9.1 Fixtures / mocks

- …

### 9.2 Required tests

| Test | Covers | Pass criterion |
|---|---|---|
| … | … | … |

## 10. Acceptance and Requirement Traceability

| Requirement ID | Spec section | Test / evidence |
|---|---|---|
| … | … | … |

## 11. Implementation Gates

Mandatory checks before the baseline is considered accepted. A failed gate reopens the related decision.

- [ ] …

## 12. Open Inputs

| Input | Needed for | Owner | Status |
|---|---|---|---|
| … | … | … | Open |

## 13. Future Compatibility

- …
