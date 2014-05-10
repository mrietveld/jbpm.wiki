> [Wiki](Home) ▸ **Web Service Page**

- [Implementation Notes](Web-Service-Implementation-Notes)

### Overview

A Web Service for BPMS that interfaces with the execution server. 
See [BPMSPL-36](https://issues.jboss.org/browse/BPMSPL-36).

### Goals

Implement a Web Service that exposes the same functionality as the REST and JMS API's.

### Current Status

Started working on initial implementation version ("draft"). Figured out basic mechanics of WSDL use. 

Possible design issues that I need to sort out: 
- versioning of the WSDL/web services (Talk to Babo?)

### Work Plan

- Proof-of-concept with basic arquillian test
- Execute operation
- Runtime operations
  - Documentation
  - Documentation
- Human-task operations
  - Documentation
- History operations
  - Documentation
- Deployment operations? 
  - Documentation

### Tentative schedule

Milestones | Dates | Focus | Deliverable
---------- | ----- | ----- | -----------
Proof-of-Concept  | apr 28 | Dependency and basic impl issues | PoC project that will support further development           
Execute           | may 15? | Basic execute WS                | code, tests, documentation
Runtime/Processes | may 23? | Basic proces WS                 | code, tests, documentation
Human-Task        | may 23? | Basic task WS                   | code, tests, documentation
History           | may 23? | Basic history WS                | code, tests, documentation

### Task Breakdown

### Coordination with other teams

- Documentation
- QE/QA

