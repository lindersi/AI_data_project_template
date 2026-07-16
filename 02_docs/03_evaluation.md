# Evaluation and Findings

Research, options, trade-offs, and findings. When a topic concludes, record a short `D-###` in the decisions log and leave only a pointer here.

Duplicate topic sections as needed (`## 2. …`, `## 3. …`).

---

## How to use this document

1. State the decision problem and requirements it must satisfy.
2. Define **mandatory gates** (fail = ineligible) and optional weighted criteria.
3. Document candidates with pros, cons, evaluation focus, and sources.
4. Score only after gates; mark scores as hypothesis until measured.
5. Record the recommendation and what must be validated in implementation.

---

## 1. `<Topic>` Evaluation

### 1.1 Problem statement

What must be selected and why. List workloads or capabilities that drive the choice.

| Workload / need | Character | Relevant requirements |
|---|---|---|
| … | … | … |

**Evaluation boundary:** …

**Design alignment:** Link to [02_concept.md](02_concept.md) contracts this must satisfy.

### 1.2 Evaluation criteria

#### Mandatory gates

| Gate | Requirement basis |
|---|---|
| … | … |

#### Weighted criteria *(for candidates that pass gates)*

| Criterion | Weight | Rationale / requirement basis |
|---|---:|---|
| … | % | … |
| **Total** | **100%** | |

### 1.3 Candidate options

#### Option A: `<name>`

**Status:** Under evaluation / Selected / Not selected

**Proposed allocation / fit:**
- …

**Pros:**
- …

**Cons:**
- …

**Evaluation focus:**
- …

**Sources:** …

---

#### Option B: `<name>`

*(same subsections as Option A)*

### 1.4 Trade-off matrix

Desk scores are hypotheses until measured on the same workload. A weighted score does not override a failed mandatory gate.

| Criterion | Weight | A | B | … |
|---|---:|---:|---:|---:|
| … | % |  |  |  |

### 1.5 Critical questions resolved during review

#### `<question>`

**Answer / resolution:** …

### 1.6 Decision

**Recommendation:** …  
**Conditions / validation gates:** …  
**Formal record:** [05_decisions.md](05_decisions.md) (D-###)

---

## 2. `<Next topic>` Evaluation

*(Copy the section 1 pattern.)*

---

## Open questions

| ID | Question | Blocks | Owner | Status |
|---|---|---|---|---|
| Q-01 | … | … | … | Open |
