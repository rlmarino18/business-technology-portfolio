# Business & Technology Portfolio — Development & Time Log

This log tracks time invested across technical learning, portfolio development, evaluation, documentation.

Its purpose is to provide a clear record of:

- technical capability development
- featured-project progression
- product reasoning and decision-making
- evaluation and experimentation work
- portfolio documentation
- technical and product learning

Progress is tracked by **session number rather than calendar day**.

Multiple sessions may be completed on the same day, and gaps between sessions do not affect the learning sequence. Calendar dates are retained for time accounting and project history, while session numbers reflect the actual order of development.

---

# Summary

## Technical Learning by Area

| Category | Hours |
|---|---:|
| Foundations | 0.0 |
| Python | 7.33 |
| Data Analysis | 2.75 |
| Machine Learning | 0.0 |
| Applied AI | 0.0 |
| AI Systems | 0.0 |
| **Total Learning Time** | **10.08** |

> Learning-area hours represent the technical capability developed during portfolio work. Project hours are tracked separately below because the same session may simultaneously contribute to both technical learning and a featured project. These totals should not be added together.

---

# Portfolio Investment by Project

| Project | Status | Hours |
|---|---|---:|
| Business Performance & Margin Improvement Diagnostic | Complete | 5.75 |
| Strategic Growth & Operating Plan | Complete | 2.00 |
| AI-Enabled Business Transformation | Not Started | 0.0 |
| Executive Brief Generator | Complete | 45.25 |
| Support Triage System | Complete | 7.83 |
| **Total Portfolio Project Time** |  | **60.83** |

> Portfolio project hours represent verified or conservatively reconstructed time invested in building, testing, evaluating, and documenting featured projects. Historical development time may be reconstructed when supported by project logs, Git history, and file modification timestamps.

> Technical Learning hours and Portfolio Project hours measure different dimensions of the work and should not be added together. Technical Learning currently reflects the structured learning sessions tracked in this portfolio, while Portfolio Project hours may also include verified development completed before those sessions began.

---


# Project Milestones

These milestones preserve significant portfolio-development events. Duration is included when focused development time can be verified or conservatively reconstructed; otherwise it remains unlogged and excluded from time totals.

## Strategic Growth & Operating Plan Completion

**Date:** November 28, 2026  
**Project:** Strategic Growth & Operating Plan  
**Status:** Complete  
**Duration:** 2 hours

### Work Completed

- Built the CAVA current-state growth and unit-economics analysis
- Evaluated restaurant growth, same-store productivity, and restaurant-level margins
- Analyzed G&A leverage, operating margin, pre-opening costs, and capital intensity
- Built accelerated-expansion sensitivity scenarios
- Built same-store productivity sensitivity scenarios
- Built scalable-infrastructure sensitivity scenarios
- Compared strategic alternatives across economic impact, capital requirements, risk, and time to value
- Built a weighted prioritization scorecard
- Stress-tested prioritization under Balanced, Growth-First, and Efficiency-First decision lenses
- Developed a 12–24 month operating plan
- Completed the executive recommendation
- Documented assumptions, limitations, and evidence boundaries
- Completed project QA and marked the flagship Complete

### Key Lessons

- Strategy is resource allocation under constraints
- Growth quality matters as much as growth quantity
- Scenario models support decisions rather than predict outcomes
- Capital, management bandwidth, training, systems, and executive attention can all constrain growth
- Recommendations should distinguish reported facts, calculations, assumptions, and judgment
- A strong operating plan converts strategy into sequencing, metrics, decision rules, and adaptation

---

## Pace Applied AI Portfolio Integration

**Date:** November 28, 2026  
**Area:** Portfolio Architecture / Technical Development  
**Status:** Complete  
**Duration:** Unlogged

### Work Completed

- Integrated Pace Applied AI graduate study into the existing capability-based portfolio structure
- Preserved the current Foundations → Python → Data → ML → Applied AI → AI Systems architecture
- Updated the learning roadmap for the 2026–2027 development priorities
- Mapped Pace Python and database coursework into existing technical capability tracks
- Updated the Ticket Triage README to reflect demonstrated Python capability
- Added graduate-study context to the employer-facing portfolio README
- Preserved capability-based organization rather than creating course-number or semester folders

### Key Lessons

- Academic work should strengthen capability tracks rather than become a separate portfolio identity
- Course completion is weaker evidence than demonstrated implementation capability
- Portfolio artifacts should be retained when they demonstrate implementation, analysis, testing, debugging, evaluation, or business application
- Graduate study should deepen the technical side of the existing Business & Technology portfolio rather than create a parallel academic repository

---

# Session Log

## September 2026

### Session 1 — Ticket Triage Foundations

**Date:** September 27, 2026  
**Area:** Python Foundations  
**Project:** Support Triage System  
**Duration:** 50 minutes

**Concept Tags:** PCEP Core · Practical / Portfolio

### Objective

Build a simple deterministic support-ticket classification system using Python.

### Work Completed

- Created ticket dataset
- Built `classify_ticket()` function
- Used `if / elif / else`
- Applied Boolean logic
- Iterated through tickets
- Counted classification outcomes
- Documented exercise in README
- Created Git feature branch
- Committed changes
- Opened and merged pull request

### Technical Concepts

- Dictionaries
- Functions
- Conditionals
- Boolean operators
- Loops
- Basic aggregation
- Git branches
- Pull requests

### Lessons Learned

Rule ordering matters when multiple conditions can match the same input.

The most restrictive or highest-priority condition should be evaluated first so that a broader rule does not incorrectly capture a case intended for a more important classification.

### Product & Strategy Application

A deterministic rules-based system can provide a transparent baseline before introducing machine learning.

This makes it possible to evaluate whether additional model complexity creates enough measurable product value to justify higher cost, lower explainability, or additional operational complexity.

---

### Session 2 — Variables, Booleans & SLA Logic

**Date:** September 27, 2026  
**Area:** Python Foundations  
**Project:** Support Triage System  
**Duration:** 30 minutes

**Concept Tags:** PCEP Core · PCAP Foundation · Practical / Portfolio

### Objective

Understand variables, data types, comparison operators, Boolean values, function return behavior, and reusable business logic by adding SLA breach detection.

### Work Completed

- Added `is_sla_breached()` function
- Retrieved values from ticket dictionaries
- Defined an SLA business-rule threshold
- Compared ticket age against the SLA threshold
- Returned Boolean SLA status
- Integrated SLA status into ticket output
- Debugged a missing dictionary brace
- Corrected indentation issues
- Reinforced the difference between `print()` and `return`
- Separated ticket priority from SLA compliance

### Technical Concepts

- Variables
- Dictionaries
- Integers
- Strings
- Booleans
- Comparison operators
- Functions
- `return`
- Type hints
- Indentation
- Syntax debugging
- Business-rule separation

### Lessons Learned

Comparison expressions return Boolean values: `True` or `False`.

Business-rule thresholds should be separated from record-specific data so the logic remains clear, reusable, and easy to modify.

A Python `SyntaxError` may point to where Python finally recognizes a problem rather than the exact location where the error originally occurred.

`print()` displays a value to the user, while `return` sends a value back to the code that called the function.

### Product & Strategy Application

Priority and SLA compliance represent different product dimensions.

Priority reflects the **business urgency** of a ticket, while SLA status reflects whether a **service commitment** has been met.

Keeping these dimensions separate makes the system easier to reason about, modify, measure, and eventually evaluate against more advanced approaches.

### Session 3 — Loops, Collections & Reusable Decision Logic

**Date:** September 29, 2026  
**Area:** Python Foundations  
**Project:** Support Triage System  
**Duration:** 30 minutes

**Concept Tags:** PCEP Core · Practical / Portfolio

### Objective

Understand how Python lists and `for` loops can repeatedly apply reusable decision logic across multiple support-ticket records.

### Work Completed

- Reviewed variables, Booleans, dictionary access, functions, and `return`
- Reinforced the distinction between values and data types
- Distinguished lists from dictionaries
- Practiced tracing `for` loops manually
- Applied `is_sla_breached()` across multiple tickets
- Added SLA-based review routing
- Consolidated classification and SLA logic into one ticket-processing loop
- Verified classification counts remained correct
- Identified a potential stale-variable / execution-scope failure mode

### Technical Concepts

- Lists
- Dictionaries
- `for` loops
- Iteration
- Dictionary key access
- Function reuse
- Boolean conditions
- `if`
- Variable scope
- Execution frequency
- Aggregation
- Code tracing
- Logical debugging

### Lessons Learned

A `for` loop processes one item from a collection at a time, with the loop variable representing the current item. Logic that must execute for every record needs to remain inside the loop.

Code can be syntactically valid while still producing incorrect behavior if logic executes at the wrong scope or frequency.

### Product & Strategy Application

The triage prototype now behaves as a simple decision pipeline: each ticket is classified, evaluated for SLA status, conditionally routed for review, and included in aggregate metrics.

This provides a deterministic baseline that can later be compared against ML-assisted classification or routing approaches.

### Session 4 — Boolean Logic & Compound Decision Rules

**Date:** September 30, 2026  
**Duration:** 30 minutes  
**Project:** Support Triage System  
**Learning Area:** Python Foundations

## Objective

Strengthen Boolean logic and combine multiple conditions to create more precise escalation decisions.

## Work Completed

- Reviewed `and`, `or`, and `not`
- Practiced compound Boolean expressions
- Combined ticket classification with SLA status
- Added escalation logic requiring both a `HIGH` classification and a breached SLA

Implemented:

    if result == "HIGH" and sla_status:
        print(ticket["id"], "requires escalation")

Validated that only `T001` and `T006` met both escalation conditions.

## Technical Concepts

- Boolean expressions
- `and`
- `or`
- `not`
- compound conditions
- nested decision logic

## Product Capability Developed

Developed the ability to combine multiple operational signals into one product decision.

The system now distinguishes between tickets requiring SLA review and tickets requiring escalation.

## Product Decision / Insight

A single signal is often insufficient for a meaningful automated decision. An SLA breach alone may not justify escalation, and a HIGH-priority ticket alone may not have breached service expectations.

## Failure Mode / Edge Case

Using `or` instead of `and` would significantly increase escalation volume by escalating tickets that satisfy only one condition.

## Lessons Learned

- `and` requires both conditions to be true
- `or` requires only one condition to be true
- Boolean operators directly encode business policy
- small logical changes can materially change product behavior

---

### Session 5 — Lists as Working Queues

**Date:** September 30, 2026  
**Duration:** 30 minutes  
**Project:** Support Triage System  
**Learning Area:** Python Foundations

## Objective

Use Python lists to persist escalation decisions and create a reusable working queue.

## Work Completed

Created an empty escalation queue:

    escalation_queue = []

Added qualifying ticket IDs:

    if result == "HIGH" and sla_status:
        escalation_queue.append(ticket["id"])
        print(ticket["id"], "requires escalation")

Added aggregate output after all tickets were processed:

    print("Escalation Queue:", escalation_queue)
    print("Escalation Count:", len(escalation_queue))

Validated:

    Escalation Queue: ['T001', 'T006']
    Escalation Count: 2

## Technical Concepts

- empty lists
- `.append()`
- `len()`
- list methods
- loop scope
- aggregation
- storing results for later use

## Product Capability Developed

Moved the system from printing individual decisions to maintaining a reusable operational output.

The escalation queue can later support:

- human review
- ticket assignment
- reporting
- workflow integrations
- escalation metrics

## Product Decision / Insight

A decision system becomes more useful when its outputs can be stored and consumed by another process. Printing a decision communicates an event; maintaining a queue creates structured output that another workflow can use.

## Failure Mode / Edge Case

Placing aggregate queue output inside the loop produces incomplete intermediate results. The queue must also be initialized outside the loop so earlier results are preserved.

## Lessons Learned

- `.append()` adds an item to a list
- `len()` returns the number of elements
- list initialization location matters
- code inside a loop executes once per item
- aggregate outputs usually belong after the loop

---

### Session 6 — Indexing, Membership & Duplicate Prevention

**Date:** September 30, 2026  
**Duration:** 30 minutes  
**Project:** Support Triage System  
**Learning Area:** Python Foundations

## Objective

Learn list indexing and membership checks while protecting the escalation workflow from duplicate entries.

## Work Completed

Reviewed:

- zero-based indexing
- `in`
- `not in`
- nested `if` statements

Added duplicate prevention:

    if result == "HIGH" and sla_status:
        if ticket["id"] not in escalation_queue:
            escalation_queue.append(ticket["id"])

        print(ticket["id"], "requires escalation")

Validated:

    Escalation Queue: ['T001', 'T006']
    Escalation Count: 2

## Technical Concepts

- zero-based indexing
- list membership
- `in`
- `not in`
- nested conditions
- duplicate prevention
- `IndexError`
- basic idempotency

## Product Capability Developed

Introduced protection against duplicate downstream actions.

This is an early example of idempotent workflow behavior: repeated processing should not create unintended duplicate effects.

## Product Decision / Insight

Duplicate prevention matters because repeated automated actions can create duplicate escalations, notifications, assignments, incorrect reporting, and unnecessary operational work.

## Failure Mode / Edge Case

Without:

    ticket["id"] not in escalation_queue

the same ticket could be added multiple times if the routing logic were executed repeatedly.

Attempting to access a list position that does not exist can also produce an `IndexError`.

## Lessons Learned

- Python indexing begins at `0`
- `in` tests whether a value exists
- `not in` tests whether a value does not exist
- nested conditions allow more precise logic
- duplicate prevention is both a programming and product-reliability concern

---

### Session 7 — Functions, Parameters & Reusable Routing Logic

**Date:** September 30, 2026  
**Duration:** 30 minutes  
**Project:** Support Triage System  
**Learning Area:** Python Foundations

## Objective

Refactor escalation logic into a reusable function and strengthen understanding of parameters, arguments, return values, and separation of concerns.

## Work Completed

Created:

    def should_escalate(result: str, sla_status: bool) -> bool:
        return result == "HIGH" and sla_status

Replaced the inline escalation condition with:

    if should_escalate(result, sla_status):
        if ticket["id"] not in escalation_queue:
            escalation_queue.append(ticket["id"])

        print(ticket["id"], "requires escalation")

Validated the complete workflow:

    T001 requires SLA review
    T001 requires escalation
    T001 -> HIGH | SLA Breached: True
    T002 -> NORMAL | SLA Breached: False
    T003 -> CRITICAL | SLA Breached: False
    T004 requires SLA review
    T004 -> NORMAL | SLA Breached: True
    T005 requires SLA review
    T005 -> NORMAL | SLA Breached: True
    T006 requires SLA review
    T006 requires escalation
    T006 -> HIGH | SLA Breached: True
    {'CRITICAL': 1, 'HIGH': 2, 'NORMAL': 3}
    Escalation Queue: ['T001', 'T006']
    Escalation Count: 2

## Technical Concepts

- function definition
- parameters
- arguments
- Boolean return values
- type hints
- reusable decision logic
- function placement
- separation of concerns
- refactoring

## Product Capability Developed

Separated escalation policy from workflow execution.

Instead of embedding the business rule directly inside the processing loop, the system now expresses it through:

    should_escalate(...)

This makes the rule easier to understand, modify, test, reuse, and explain.

## Product Decision / Insight

Business rules should be isolated from workflow execution where practical.

This improves maintainability because the escalation policy can change without requiring the entire processing loop to be redesigned.

## Failure Mode / Edge Case

Function placement and indentation matter. Defining the function in the wrong location or placing workflow logic after a `return` statement can create unreachable or incorrectly scoped code.

Parameter and argument terminology also requires continued reinforcement:

- **Parameter** = placeholder defined by the function
- **Argument** = actual value supplied when calling it

Example:

    should_escalate("HIGH", True)

Here:

- `result` and `sla_status` are parameters
- `"HIGH"` and `True` are arguments

## Lessons Learned

- functions make decision logic reusable
- parameters define what information a function needs
- arguments provide the actual values
- `return` sends a value back to the caller
- Boolean functions are useful for business decision rules
- refactoring improves readability and maintainability

### Session 8 — Input Validation & Defensive Decision Logic

**Date:** October 2, 2026  
**Duration:** 30 minutes  
**Project:** Support Triage System  
**Learning Area:** Python Foundations

## Objective

Add input validation to the ticket-triage workflow so incomplete tickets are identified before classification, SLA evaluation, and escalation logic.

## Work Completed

Created a required-fields list:

    required_fields = [
        "id",
        "category",
        "priority",
        "age_hours",
        "customer_tier"
    ]

Created a reusable validation function:

    def has_required_fields(ticket: dict) -> bool:
        for field in required_fields:
            if field not in ticket:
                return False

        return True

Tested the validation function against both an incomplete ticket and an existing valid ticket:

    print("Invalid Ticket Valid:", has_required_fields(invalid_ticket))
    print("Existing Ticket Valid:", has_required_fields(tickets[0]))

Validated the expected result:

    Invalid Ticket Valid: False
    Existing Ticket Valid: True

Integrated validation into the main processing loop:

    for ticket in tickets:
        if not has_required_fields(ticket):
            print(ticket.get("id", "UNKNOWN"), "has missing required fields")
            continue

Added an intentionally incomplete ticket:

    {
        "id": "T007",
        "category": "billing",
        "priority": 4
    }

Validated the complete workflow:

    Invalid Ticket Valid: False
    Existing Ticket Valid: True
    T001 requires SLA review
    T001 requires escalation
    T001 -> HIGH | SLA Breached: True
    T002 -> NORMAL | SLA Breached: False
    T003 -> CRITICAL | SLA Breached: False
    T004 requires SLA review
    T004 -> NORMAL | SLA Breached: True
    T005 requires SLA review
    T005 -> NORMAL | SLA Breached: True
    T006 requires SLA review
    T006 requires escalation
    T006 -> HIGH | SLA Breached: True
    T007 has missing required fields
    {'CRITICAL': 1, 'HIGH': 2, 'NORMAL': 3}
    Escalation Queue: ['T001', 'T006']
    Escalation Count: 2

## Technical Concepts

- input validation
- required fields
- dictionary membership
- `in`
- `not in`
- `.get()`
- fallback values
- Boolean validation functions
- `not`
- `continue`
- fail-fast logic
- defensive programming
- control flow

## Product Capability Developed

Added a validation layer before downstream decision logic.

Instead of assuming that every incoming ticket contains complete data, the system now checks whether the required fields exist before attempting classification.

The workflow now follows:

    Input
      ↓
    Validation
      ↓
    Valid? ── No → Flag and skip
      ↓ Yes
    Classification
      ↓
    SLA Evaluation
      ↓
    Escalation

This makes the workflow more resilient to malformed or incomplete input.

## Product Decision / Insight

Invalid inputs should be stopped before they enter downstream business logic.

Once a ticket has already been determined to be incomplete, continuing into classification or SLA processing creates unnecessary work and increases the risk of runtime errors or incorrect decisions.

Validation therefore acts as a control layer protecting the rest of the workflow.

## Failure Mode / Edge Case

Attempting to process a ticket without all required fields can cause downstream failures.

For example:

    ticket["age_hours"]

will raise a `KeyError` if `"age_hours"` does not exist.

The validation function prevents this by checking each required key before processing continues.

Dictionary membership also required reinforcement:

    "priority" in ticket

checks whether `"priority"` exists as a **key**, not whether a particular value exists.

Safe dictionary access also required reinforcement:

    ticket.get("id", "UNKNOWN")

means:

- return the value associated with `"id"` if the key exists
- return `"UNKNOWN"` if the key does not exist

`continue` changes control flow by immediately ending the current loop iteration and moving to the next ticket.

## Lessons Learned

- validate incoming data before applying business logic
- dictionary membership checks keys rather than values
- `not in` is useful for detecting missing required fields
- `.get()` provides safer dictionary access when a key may be missing
- Boolean functions can encapsulate validation rules
- `not` reverses a Boolean result
- `continue` skips the remainder of the current loop iteration
- fail-fast logic prevents unnecessary downstream processing
- validation improves reliability and makes workflow failures easier to control


### Session 9 — Value Validation & Defensive Business Rules

**Date:** October 2, 2026  
**Duration:** 30 minutes  
**Project:** Support Triage System  
**Learning Area:** Python Foundations

## Objective

Extend ticket validation beyond required-field checks by validating whether incoming values satisfy defined business rules before downstream processing.

## Work Completed

- Added an intentionally malformed ticket with invalid business values
- Demonstrated that required-field validation alone can allow invalid data downstream
- Created `has_valid_values()` as a separate validation function
- Added priority-range validation
- Added non-negative ticket-age validation
- Added supported customer-tier validation
- Tested invalid priority, age, and customer-tier scenarios
- Integrated value validation into the main processing loop
- Used `continue` to stop invalid records before classification, SLA evaluation, aggregation, or escalation
- Removed temporary validation test data after confirming expected behavior

## Technical Concepts

- value validation
- range checks
- list membership
- Boolean functions
- defensive programming
- fail-fast control flow
- `continue`
- separation of concerns
- input quality
- business-rule validation

## Product Capability Developed

Expanded the triage workflow from structural validation to layered input validation.

The processing flow now follows:

    Input
      ↓
    Required Fields Present?
      ↓
    Values Valid?
      ↓
    Classification
      ↓
    SLA Evaluation
      ↓
    Escalation

Invalid records are prevented from influencing downstream decisions or aggregate metrics.

## Product Decision / Insight

A record can be structurally complete while still containing invalid business data.

Separating required-field validation from value validation makes failures easier to diagnose, rules easier to modify, and downstream decision logic more reliable.

## Failure Modes / Edge Cases

Testing exposed several data-quality risks:

- priority values outside the supported range
- negative ticket age
- unsupported customer tiers
- syntactically valid records influencing metrics despite invalid business values
- malformed temporary test structures producing Python type errors

## Lessons Learned

- field presence and field validity are different concerns
- validation should occur before downstream decision logic
- invalid records should fail fast
- `continue` prevents rejected records from affecting later processing
- separate validation functions improve clarity and maintainability
- syntactically valid data can still be operationally invalid

---


### Session 10 — Type Validation & Defensive Input Handling

**Date:** October 3, 2026  
**Duration:** 30 minutes  
**Project:** Support Triage System  
**Learning Area:** Python Foundations


## Objective

Add explicit data-type validation so malformed values are rejected before business-value comparisons or downstream decision logic can execute.

## Work Completed

- Added `T009` with an intentionally invalid priority type
- Reproduced a `TypeError` caused by comparing a string priority against integers
- Added `has_valid_types()` using `isinstance()`
- Validated expected types for ticket ID, category, priority, age, and customer tier
- Inserted type validation between required-field validation and value validation
- Corrected validation-order bugs in the main processing loop
- Confirmed distinct failure handling for missing fields, invalid values, and invalid data types
- Verified invalid records no longer affect classification counts or escalation results

## Technical Concepts

- `isinstance()`
- Python data types
- type validation
- `TypeError`
- validation ordering
- defensive programming
- fail-fast control flow
- separation of concerns
- input contracts
- downstream dependency protection

## Product Capability Developed

Expanded the support-triage validation pipeline from two layers to three:

    Input
      ↓
    Required Fields Present?
      ↓
    Correct Data Types?
      ↓
    Values Valid?
      ↓
    Classification
      ↓
    SLA Evaluation
      ↓
    Escalation

Each validation stage establishes a guarantee required by the next stage.

## Product Decision / Insight

Validation order is part of system design.

A value-range check cannot safely execute until the system knows:

1. the required field exists
2. the field contains a compatible data type

Type validation therefore protects both business logic and system reliability.

## Failure Modes / Edge Cases

- missing keys can cause `KeyError`
- incompatible types can cause `TypeError`
- correctly typed values can still violate business rules
- incorrect validation ordering can allow malformed records downstream
- calling the wrong validation function can make error messages misleading

## Lessons Learned

- structural validity, type validity, and business-value validity are separate concerns
- `isinstance()` checks whether a value matches an expected Python type
- validation layers should execute in dependency order
- `continue` prevents rejected records from reaching downstream processing
- classification should occur only after every validation layer passes
- aggregate metrics should contain only successfully validated records

---


### Session 11 — Exceptions & Controlled Error Handling

**Date:** October 5, 2026  
**Duration:** 1.0 hour  
**Project:** Support Triage System  
**Learning Area:** Python Foundations

## Objective

Understand how Python exception handling complements preventive input validation and use controlled failure handling to keep a ticket-processing workflow operational when unexpected runtime errors occur.

## Work Completed

- reproduced an unhandled `KeyError` using direct dictionary access
- added a targeted `try / except KeyError` handler
- captured the exception object using `as error`
- compared direct dictionary access with `.get()` fallback behavior
- integrated exception handling into the main ticket-processing loop
- handled both `KeyError` and `TypeError`
- debugged a `SyntaxError` caused by using `continue` outside a loop
- corrected the exception handler's scope and placement
- injected a controlled `TypeError` into T003 to validate the recovery path
- verified the workflow continued processing subsequent tickets after the simulated failure
- observed the effect of failed processing on aggregate classification metrics
- removed the simulated failure and restored the expected baseline output

## Technical Concepts

- `try`
- `except`
- `KeyError`
- `TypeError`
- exception objects
- `raise`
- targeted exception handling
- loop control with `continue`
- dictionary access
- defensive programming
- graceful degradation
- failure isolation
- metric integrity

## Product Capability Developed

The triage workflow now separates preventive validation from runtime-failure containment.

    Raw Ticket
        ↓
    Required-Field Validation
        ↓
    Type Validation
        ↓
    Business-Value Validation
        ↓
    Protected Processing
        ↓
    Classification + SLA Evaluation
        ↓
    Runtime Failure?
       ↙       ↘
     Yes        No
      ↓          ↓
    Handle     Continue
    + Skip     Workflow
        ↓
    Metrics / Escalation

Known malformed inputs are rejected before processing, while unexpected processing failures can be contained without terminating the entire workflow.

## Product Decision / Insight

Validation and exception handling solve different reliability problems.

Validation prevents known invalid states from reaching downstream logic.

Exception handling protects the application when a runtime failure still occurs despite preventive controls.

A handled failure can preserve system availability while still changing downstream metrics. During controlled failure injection, T003 was excluded from classification results and the CRITICAL count changed from one to zero.

This demonstrates that graceful degradation must be paired with observability and explicit policies for failed records.

## Failure Modes / Edge Cases

- direct dictionary access to a missing key can raise `KeyError`
- incompatible operations can raise `TypeError`
- broad exception handling can hide unrelated defects
- `continue` cannot execute outside a loop
- incorrect indentation can place exception handling outside its intended processing scope
- failed records may silently distort aggregate metrics if failure counts are not tracked separately
- exception handling can preserve availability without guaranteeing data completeness

## Lessons Learned

- validation should remain the primary defense against known bad input
- exception handling is a secondary safety layer for runtime failures
- specific exception classes are preferable to indiscriminate exception catching
- `as error` provides access to the actual exception object
- `continue` allows one failed record to be isolated without stopping the complete batch
- controlled failure injection is useful for validating recovery behavior
- successful error handling does not automatically mean downstream metrics remain representative
- reliability design must account for both application continuity and data integrity

---


### Session 12 — File I/O & Persistent Data

**Date:** October 7, 2026  
**Duration:** 1.0 hour  
**Project:** Support Triage System  
**Learning Area:** Python Foundations

## Objective

Move the ticket-triage workflow beyond hard-coded in-memory data by introducing persistent file input/output, structured JSON ingestion, reusable file-loading logic, and controlled handling of external-data failures.

## Work Completed

- created and read an external text file using `open(..., "r")`
- used `.read()` and `.strip()` to load and clean text content
- wrote workflow results to a text file using `"w"` mode
- appended additional results using `"a"` mode
- used `with open(...)` context managers for automatic resource cleanup
- created and loaded a single JSON ticket using `json.load()`
- serialized a Python dictionary to JSON using `json.dump()`
- formatted JSON output with `indent=2`
- loaded a JSON array into a Python `list[dict]`
- accessed nested list and dictionary values
- routed JSON-loaded tickets through existing classification and SLA logic
- reused existing required-field, type, and value validation for externally loaded records
- created `process_ticket()` to establish a single reusable ticket-processing path
- moved `import json` to the module import section
- introduced `BASE_PATH` to centralize shared file-path configuration
- handled missing input files with `FileNotFoundError`
- handled malformed JSON with `json.JSONDecodeError`
- tested both failure paths using controlled failure injection
- restored valid input and confirmed normal behavior
- extracted file-loading behavior into `load_tickets_from_json()`
- added a `list[dict]` return type hint to the loader

## Technical Concepts

- file I/O
- persistent data
- `open()`
- read mode (`"r"`)
- write mode (`"w"`)
- append mode (`"a"`)
- context managers
- `.read()`
- `.write()`
- `.strip()`
- JSON
- `json.load()`
- `json.dump()`
- serialization
- deserialization
- JSON arrays
- nested data access
- `list[dict]`
- centralized configuration
- file paths
- `FileNotFoundError`
- `JSONDecodeError`
- graceful degradation
- controlled failure testing
- reusable ingestion functions
- DRY
- separation of concerns

## Product Capability Developed

The triage workflow can now consume externally stored structured data rather than depending entirely on records embedded directly in the Python source code.

The ingestion architecture now follows:

    External JSON File
            ↓
    load_tickets_from_json()
            ↓
    JSON Parsing
            ↓
    Python list[dict]
            ↓
    process_ticket()
            ↓
    Required-Field Validation
            ↓
    Type Validation
            ↓
    Value Validation
            ↓
    Classification + SLA Evaluation

File ingestion and ticket processing are now separate responsibilities.

`load_tickets_from_json()` owns external file access, JSON parsing, and file-related recovery behavior.

`process_ticket()` owns ticket validation and business processing.

This creates a cleaner boundary for replacing file-based input later with APIs, databases, queues, or uploaded files without rewriting the underlying ticket-processing logic.

## Product Decision / Insight

External inputs should not be trusted simply because they were successfully loaded.

A production-oriented ingestion workflow must account for both:

1. failures in the transport or storage layer, such as a missing file
2. failures in the data representation layer, such as malformed JSON

Successfully parsing a record also does not make that record business-valid. The existing validation pipeline must still run before automated decisions or metrics are produced.

Separating ingestion from processing reduces coupling and makes future integration changes safer.

## Failure Modes / Edge Cases

- incorrect file paths can raise `FileNotFoundError`
- a file may exist while containing malformed JSON
- malformed JSON raises `json.JSONDecodeError`
- direct list indexing after a failed load can create a secondary `IndexError`
- `"w"` mode overwrites existing file contents
- output files without a trailing newline can produce awkward terminal formatting
- duplicated processing logic can cause the same ticket to be processed multiple times
- repeated hard-coded paths increase maintenance risk
- external data may parse successfully while still failing structural, type, or business-value validation

## Lessons Learned

- `r` reads existing data
- `w` writes and replaces existing contents
- `a` appends to existing contents
- `with open(...)` automatically manages file cleanup
- `.strip()` removes leading and trailing whitespace from strings
- `json.load()` converts JSON file content into Python objects
- `json.dump()` serializes Python objects into JSON
- JSON arrays naturally map to Python lists
- JSON objects naturally map to Python dictionaries
- external records should pass through the same validation path as in-memory records
- targeted exception handling can preserve workflow continuity during ingestion failures
- controlled failure testing verifies recovery behavior rather than assuming it works
- centralized paths reduce duplicated configuration
- reusable loader and processing functions improve separation of concerns
- DRY reduces the risk of inconsistent behavior across multiple ingestion paths

---

## October 2026

### Session 13 — Modules, Imports & Basic Testing

**Date:** October 11, 2026  
**Area:** Python Foundations  
**Project:** Support Triage System  
**Duration:** 1 hour

### Objective

Strengthen the Support Triage System architecture through modularization, imports, and automated testing.

### Work Completed

- separated ticket classification, SLA, and escalation logic into reusable modules
- separated validation logic from orchestration
- introduced `main()` and the execution guard
- prevented import-time side effects
- added structured `unittest` coverage
- confirmed 9 automated tests passing
- reinforced separation of concerns

### Technical Concepts

- Python modules
- imports
- separation of concerns
- `main()`
- `if __name__ == "__main__"`
- `unittest`
- regression testing

---

### Session 14 — Support Triage v1 Completion

**Date:** October 11, 2026  
**Area:** Python Foundations / Portfolio Development  
**Project:** Support Triage System  
**Duration:** 30 minutes

### Objective

Close the Support Triage System as a completed supporting portfolio project.

### Work Completed

- ran the full automated test suite
- confirmed 9 of 9 tests passing
- completed the project README
- documented architecture, validation, testing, business value, limitations, and future opportunities
- marked Support Triage System v1 complete

---

### Session 15 — Business Performance Diagnostic & Pandas Foundations

**Date:** October 11, 2026  
**Area:** Data Analysis  
**Project:** Business Performance & Margin Improvement Diagnostic  
**Duration:** 30 minutes

### Objective

Begin the Business Performance & Margin Improvement Diagnostic while applying introductory Pandas concepts to a real business analysis.

### Work Completed

- selected Toast as the case company
- defined the management question and decision criteria
- documented project and data requirements
- created the initial 2023–2025 financial dataset
- loaded and inspected data with Pandas
- calculated gross profit and gross margin
- calculated year-over-year revenue growth
- calculated segment gross margins
- analyzed revenue mix and mix changes
- calculated gross-profit contribution by segment
- reconciled calculations to reported gross profit
- exported a processed dataset

### Technical Concepts

- Pandas DataFrames
- `read_csv()`
- `head()`
- `shape`
- `columns`
- `dtypes`
- `info()`
- calculated columns
- `pct_change()`
- `diff()`
- `to_csv()`

### Business & Product Application

- evaluated whether margin improvement may be associated with stronger segment economics and changing revenue mix
- kept findings preliminary rather than converting them into unsupported management recommendations
- established reconciliation as a control before deeper analysis

### Session 16 — Executive Brief Generator v1.0 Completion

**Date:** October 12, 2026
**Area:** Applied AI / Product Development
**Project:** Executive Brief Generator
**Duration:** 45 minutes

### Objective

Complete and formally close Executive Brief Generator v1.0 as a validated portfolio-grade prototype.

### Work Completed

- diagnosed and corrected stale backend prompt paths
- configured local environment-variable loading for the OpenAI API
- protected the local API credential and dependency directory with `.gitignore`
- restored and validated the Node.js backend runtime
- confirmed the backend health endpoint and OpenAI configuration
- completed a fresh Stage 1 API acceptance test
- completed the full browser-based Stage 1 human-review workflow
- identified and corrected an over-classified decision during human review
- completed Stage 2 executive-brief generation
- completed final human approval
- documented the v1.0 completion decision and known production limitations
- updated the project README to reflect completion
- committed and pushed Executive Brief Generator v1.0 to GitHub

### Technical & Product Concepts

- environment-variable configuration
- API credential handling
- Node.js backend validation
- API health checks
- end-to-end acceptance testing
- human-in-the-loop AI workflows
- structured intermediate representations
- prompt-version control
- evidence preservation
- failure-mode identification
- scope discipline
- prototype completion criteria

### Business & Product Application

- validated that the two-stage workflow can convert fragmented operational information into structured and executive-ready output while retaining human control
- demonstrated why human approval remains necessary even when model output is largely correct
- distinguished portfolio-grade product completion from production SaaS readiness
- closed v1.0 without adding nonessential features such as authentication, analytics, or production deployment infrastructure


### Session 17 — Data Analysis Foundations & Toast Performance Analysis

**Date:** October 12, 2026
**Area:** Data Analysis
**Project:** Business Performance & Margin Improvement Diagnostic
**Duration:** 1 hour 15 minutes

### Objective

Continue Data Analysis foundations while immediately applying each concept to the Toast Business Performance & Margin Improvement Diagnostic.

### Work Completed

- practiced Boolean filtering using single and multiple conditions
- used `.loc[]` for combined row and column selection
- ranked performance with `sort_values()`
- identified extreme observations with `nlargest()` and `nsmallest()`
- summarized metrics using `.agg()`
- inspected structural missing values with `isna()`
- created analysis-specific subsets using `dropna()`
- checked exact-row and business-key duplicates
- generated descriptive statistics with `describe()`
- installed and used Matplotlib for analytical visualization
- created and saved five management-oriented charts
- compared consolidated and segment gross-margin trends
- analyzed revenue-mix changes
- analyzed absolute and relative gross-profit contribution by segment
- calculated 2023–2025 gross-profit change by segment
- calculated each segment’s contribution to consolidated gross-profit growth
- calculated gross-margin change in percentage points
- calculated revenue-mix change in percentage points
- documented preliminary findings and the current management hypothesis
- committed and pushed the analysis and chart artifacts to GitHub

### Technical Concepts

- Boolean masks
- compound filtering with `&`
- `.loc[]`
- `sort_values()`
- `nlargest()` and `nsmallest()`
- `.agg()`
- `isna()`
- `dropna()`
- `duplicated()`
- `describe()`
- Matplotlib line charts
- Matplotlib bar charts
- chart persistence with `savefig()`
- absolute values versus percentage shares
- percentage change versus percentage-point change

### Business & Product Application

- identified 2025 as the strongest observed combination of revenue growth and gross margin
- established that consolidated gross margin improved materially from 2023 through 2025
- identified Fintech as the largest absolute contributor to gross-profit growth
- identified Subscription as an increasingly important contributor to margin quality
- identified Hardware & Services as a persistent gross-profit drag
- observed a favorable revenue-mix shift toward Subscription and away from Hardware & Services
- distinguished correlation and association from causal attribution
- documented a preliminary management hypothesis for deeper margin decomposition


---

### Session 18 — Gross Margin Decomposition

**Date:** October 14, 2026
**Area:** Data Analysis
**Project:** Business Performance & Margin Improvement Diagnostic
**Duration:** 1 hour

### Objective

Move from descriptive margin analysis toward diagnostic analysis by decomposing Toast's 2023–2025 consolidated gross-margin expansion into its underlying mathematical drivers.

### Work Completed

- reviewed weighted-average margin mechanics
- distinguished revenue mix from segment margin and weighted-margin contribution
- debugged Python variable-scope and code-placement issues
- calculated segment revenue mix and segment gross margins for decomposition
- calculated each segment's weighted contribution to consolidated gross margin
- reconciled weighted segment margins to reported consolidated gross margin
- explicitly accounted for unallocated intangible amortization
- calculated 2023–2025 revenue-mix effects
- calculated within-segment margin effects
- calculated interaction effects
- calculated the change in amortization drag
- built a final margin-decomposition summary table
- reconciled total explained margin change to observed gross-margin change
- created and saved a gross-margin decomposition chart
- updated analytical findings and project README
- identified the next analytical phase: operating and commercial drivers below gross profit

### Technical Concepts

- weighted averages
- revenue mix
- segment margin
- weighted-margin contribution
- Python variable scope
- `for` loops for repeated segment calculations
- `.loc[]` for base-year and end-year selection
- `pd.DataFrame()` for analytical summary tables
- dynamic column creation
- reconciliation controls
- floating-point precision
- Matplotlib bar-chart creation
- chart persistence with `savefig()`

### Analytical Concepts

- mix effect
- within-segment margin effect
- interaction effect
- unallocated-cost effect
- consolidated-margin reconciliation
- descriptive versus diagnostic analysis
- mathematical attribution versus causal attribution

### Business & Product Application

- determined that favorable revenue mix was the dominant driver of Toast's 2023–2025 gross-margin expansion
- quantified the mix effect at approximately +3.06 percentage points
- quantified the within-segment effect at approximately +0.79 percentage points
- quantified the interaction effect at approximately +0.42 percentage points
- quantified the amortization effect at approximately +0.05 percentage points
- reconciled the total explained margin change of approximately +4.31 percentage points to the observed change
- found that approximately 71% of observed gross-margin expansion was attributable to favorable revenue mix
- identified increasing Subscription exposure and declining Hardware & Services exposure as important structural contributors
- preserved the distinction between mathematical decomposition and causal explanation

### Session 19 — Business Performance & Margin Improvement Diagnostic Completion

**Date:** October 21, 2026
**Area:** Business Analysis / Financial Modeling
**Project:** Business Performance & Margin Improvement Diagnostic
**Duration:** 3 hours

### Objective

Complete the Toast Business Performance & Margin Improvement Diagnostic by extending the analysis below gross profit, identifying and modeling credible management initiatives, prioritizing recommendations, and completing final project documentation and QA.

### Work Completed

- added 2023–2025 operating-expense and operating-income data
- calculated Sales & Marketing, R&D, G&A, restructuring, and total operating expenses as percentages of revenue
- calculated operating-margin trends
- decomposed the 2023–2025 operating-margin improvement into gross-margin expansion and operating-expense leverage
- determined that approximately 35.4% of operating-margin improvement came from gross-margin expansion and 64.6% from operating-expense leverage
- identified G&A and R&D as the largest contributors to operating-expense leverage
- created an operating-margin improvement driver chart
- developed and evidence-qualified three management initiatives
- modeled subscription product-adoption scenarios
- modeled Hardware & Services gross-loss reduction scenarios
- modeled operating-expense efficiency scenarios
- calculated implementation-cost and payback sensitivities
- compared initiatives by financial impact, evidence strength, execution difficulty, risk, and modeling confidence
- prioritized the three initiatives
- completed the executive recommendation
- documented assumptions, limitations, and lessons learned
- updated the project README
- validated all analysis scripts successfully
- marked the flagship project Complete

### Technical Concepts

- operating-margin analysis
- operating-expense ratios
- operating leverage
- scenario modeling
- sensitivity analysis
- payback-period calculation
- financial-model reconciliation
- Pandas DataFrame modeling
- CSV output generation
- reproducible analytical scripts
- management-oriented visualization

### Analytical Concepts

- gross-margin versus operating-expense contribution
- operating-leverage decomposition
- improvement-pool sizing
- decision thresholds
- base / low / high sensitivity cases
- reported data versus calculated metrics
- assumptions versus forecasts
- evidence strength and modeling confidence
- financial attractiveness versus strategic feasibility

### Business & Product Application

- determined that Toast's operating margin improved from -7.43% in 2023 to 4.75% in 2025
- quantified total operating-margin improvement at approximately 12.17 percentage points
- attributed approximately 7.86 percentage points of improvement to operating-expense leverage
- prioritized preserving operating leverage as the highest-confidence management initiative
- modeled a 1.0 percentage-point OpEx efficiency improvement at approximately $61.5M of annual operating-income benefit
- modeled a 5% subscription-revenue-per-location uplift at approximately $33.6M of incremental annual gross profit
- modeled a 20% Hardware & Services gross-loss reduction at approximately $44M of annual gross-profit improvement
- preserved the distinction between attractive modeled economics and uncertain real-world attainability
- concluded that management should combine operating discipline, higher-margin recurring-revenue growth, and selective improvement of structurally weak unit economics

### Session 20 — Strategic Growth & Operating Plan Completion

**Date:** November 6, 2026  
**Area:** Strategy / Financial Modeling / Operating Planning  
**Project:** Strategic Growth & Operating Plan  
**Duration:** 2 hours

### Objective

Evaluate how CAVA should allocate capital and organizational capacity across restaurant expansion, same-store productivity, and scalable infrastructure over the next 12–24 months.

### Work Completed

- Built current-state growth and unit-economics analysis
- Evaluated restaurant growth, same-store productivity, and restaurant-level margins
- Analyzed G&A leverage, operating margin, pre-opening costs, and capital intensity
- Built expansion, productivity, and infrastructure sensitivity models
- Compared strategic alternatives
- Built and stress-tested a weighted prioritization scorecard
- Developed a 12–24 month operating plan
- Completed the executive recommendation
- Documented assumptions, limitations, and evidence boundaries
- Completed project QA and portfolio documentation

### Analytical Concepts

- Strategic resource allocation
- Unit economics
- Capital intensity
- Same-store productivity
- Operating leverage
- Scenario modeling
- Sensitivity analysis
- Weighted prioritization
- Decision criteria
- Portfolio strategy

### Business & Product Application

- Compared accelerated expansion, same-store productivity, and scalable infrastructure as competing uses of capital and organizational capacity
- Prioritized same-store productivity while maintaining disciplined restaurant expansion
- Treated infrastructure as an enabling investment rather than a standalone growth strategy
- Stress-tested the recommendation under Balanced, Growth-First, and Efficiency-First decision lenses
- Converted the strategic recommendation into a sequenced 12–24 month operating plan
- Preserved the distinction between reported data, calculated metrics, assumptions, and management judgment

### Key Lessons

- Strategy is resource allocation under constraints
- Growth quality matters as much as growth quantity
- Scenario models support decisions rather than predict outcomes
- Capital efficiency must not be claimed when implementation cost is unknown
- Organizational capacity can constrain growth as much as capital
- Operating plans require sequencing, metrics, decision rules, and adaptation

---

# Actual Time by Week

## Week Ending September 27, 2026

| Activity | Hours |
|---|---:|
| Python / Technical Learning | 1.33 |
| Product / Jira | 0.0 |
| Dedicated Portfolio Build Block | 0.0 |
| Weekly Assessment | 0.0 |
| **Total Focused Time** | **1.33** |

## Week Ending October 4, 2026

| Category | Hours |
|---|---:|
| Python / Technical Learning | 4.00 |
| Applied AI / Technical Learning | 0.00 |
| Product / Jira | 1.00 |
| Dedicated Portfolio Build Block | 0.0 |
| Weekly Assessment | 0.0 |
| **Total Focused Time** | **5.00** |


## Week Ending October 11, 2026

| Activity | Hours |
|---|---:|
| Python / Technical Learning | 1.00 |
| Data Analysis / Technical Learning | 0.50 |
| Portfolio Restructuring & Documentation | 1.00 |
| Support Triage Completion | 0.50 |
| **Total Focused Time** | **3.00** |


## Week Ending October 18, 2026

| Activity | Hours |
|---|---:|
| Executive Brief Generator Completion & Validation | 0.75 |
| Data Analysis / Business Performance Diagnostic | 2.25 |
| **Total Focused Time** | **3.00** |

## Week Ending October 25, 2026

| Activity | Hours |
|---|---:|
| Business Performance Diagnostic Completion | 3.00 |
| **Total Focused Time** | **3.00** |

## Week Ending November 8, 2026

| Activity | Hours |
|---|---:|
| Strategic Growth & Operating Plan | 2.00 |
| **Total Focused Time** | **2.00** |

> Portfolio project hours overlap with technical-learning hours and are therefore tracked separately rather than added again to the weekly total.

---

# Logging Guidelines

Each training session should record:

1. Session number
2. Date
3. Area
4. Project
5. Duration
6. Concept tags
7. Objective
8. Work completed
9. Technical concepts practiced
10. Lessons learned
11. Product & strategy application

When relevant, also record:

- PCEP concepts practiced
- PCAP concepts practiced
- Jira issue or product requirement advanced
- Bugs or failure modes discovered
- Evaluation results
- Architecture or product trade-offs
- Spaced-repetition topics that need to be revisited

Time should reflect actual focused work rather than estimated project duration.

---

# Session Numbering

Training progression is session-based rather than day-based.

For example:

```text
Session 1
Session 2
Session 3
Session 4
...
```
