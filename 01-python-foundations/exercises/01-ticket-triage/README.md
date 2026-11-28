# Ticket Triage — Python Foundations

This exercise develops the deterministic decision logic used as the baseline for the Support Triage System.

The objective is to demonstrate applied Python fundamentals through a realistic workflow rather than isolated syntax exercises.

---

## Technical Concepts Demonstrated

- **Dictionaries** — Represent structured ticket records
- **Lists** — Store tickets, required fields, and escalation queues
- **Conditionals** — Apply classification, SLA, validation, and escalation rules
- **Boolean Logic** — Combine multiple business conditions
- **Loops** — Process ticket collections and validation fields
- **Functions** — Separate reusable business and validation logic
- **Type Hints** — Define expected inputs and outputs
- **Modules** — Separate orchestration, business logic, and validation
- **File I/O** — Read, write, and append text files
- **JSON** — Load and serialize structured ticket data
- **Exception Handling** — Handle file, JSON, key, and type errors
- **Input Validation** — Validate required fields, types, and business values
- **Defensive Programming** — Reject invalid input before downstream processing
- **Unit Testing** — Validate expected workflow behavior using Python `unittest`

---

## Workflow

```text
Input
    ↓
Validation
    ↓
Classification
    ↓
SLA Check
    ↓
Escalation
    ↓
Output
```

---

## Project Structure

### `ticket_triage.py`

Coordinates the workflow.

Responsibilities include:

- Loading ticket data
- Validating inputs
- Applying business logic
- Tracking classifications
- Building the escalation queue
- Reading and writing files
- Processing JSON data

### `ticket_logic.py`

Contains deterministic business rules for:

- Priority classification
- SLA breach detection
- Escalation decisions

### `ticket_validation.py`

Contains validation logic for:

- Required fields
- Data types
- Allowed business values

### Automated Tests

Testing is split across:

- `test_ticket_logic_unittest.py`
- `test_ticket_validation_unittest.py`

Nine automated tests currently validate classification, SLA, escalation, required-field, type, and business-value behavior.

---

## Product Concepts

- **Priority Classification**
- **SLA Management**
- **Escalation Logic**
- **Input Quality**
- **Deterministic Automation**
- **Human Review**
- **Operational Reliability**

---

## Key Design Decision

The workflow uses deterministic Python rules rather than machine learning or an LLM.

For the current problem, the business rules are explicit enough that deterministic logic provides:

- Predictable behavior
- Low latency
- Low operating cost
- Clear auditability
- Straightforward testing
- No model hallucination risk

AI would become more appropriate if the workflow later required interpretation of ambiguous free-text tickets, semantic classification, or other decisions that deterministic rules cannot reliably represent.

---

## Testing

The current unit tests cover both expected and invalid behavior.

Examples include:

- Outages classified as `CRITICAL`
- Normal login tickets classified as `NORMAL`
- Tickets older than the SLA threshold detected correctly
- High-priority breached tickets escalated
- Non-breached high-priority tickets not escalated
- Complete tickets accepted
- Missing required fields rejected
- Invalid data types rejected
- Invalid business values rejected

---

## Current Improvement Opportunities

The implementation works, but several areas can be strengthened as Python capability develops:

- **Boundary Testing** — Test exact thresholds and unusual edge cases
- **Integration Testing** — Test the complete workflow rather than only individual functions
- **Refactoring** — Remove duplicated processing logic
- **State Management** — Reduce reliance on global mutable state
- **Path Handling** — Replace hardcoded paths with more robust path management
- **Function Safety** — Clarify which validation assumptions each function can rely on
- **Business Rule Clarity** — Make escalation behavior for critical tickets explicit
- **Responsibility Separation** — Reduce the number of unrelated tasks handled inside `main()`

---

## Academic Alignment

This exercise supports preparation for Pace University coursework in Python and applied artificial intelligence.

Relevant capabilities include:

- Program Logic
- Functions
- Data Structures
- Validation
- File Handling
- Error Handling
- Testing
- Debugging
- Modular Design

---

## Lessons Learned

- Start with the business rule before choosing the technology
- Validate inputs before applying downstream logic
- Separate validation, business logic, and orchestration
- Test expected behavior and failure conditions
- Prefer the simplest reliable system that solves the problem
- Add AI only when ambiguity or complexity justifies it
- Connect technical implementation choices to operational outcomes