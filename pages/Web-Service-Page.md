> [Home](Home) ▸ **Web Service Page**  
`2014-05-10`

- [Implementation Notes](Web-Service-Implementation-Notes)

### Overview

A Web Service for BPMS that interfaces with the execution server. 
See [BPMSPL-36](https://issues.jboss.org/browse/BPMSPL-36).

### Goals

Implement a Web Service that exposes the same functionality as the REST and JMS API's.

#### Primary 6.1 goals
- Execute/Command web service
- Execute/Command client side code
- Execute/Command documentation
- Execute/Command integration tests

#### Nice-to-have
- Process web service
- Task web service
- Runtime web service
- History web service
- Deployment web service
- Project web service

These goals get exponentially easier with each goal because of accumulated experience, existing
implementation code and existing test framework code.

### Current Status

May 10th:
- I've created the WSDL's and structure for all webservices. 
- Maciej has provided some good feedback, I need to respond to that. 
- Versioning has been implemented (double check UDDI versioning article that Kurt pointed out!)
- I've implemented the execute operation, but not had time to test it

May 14th: 
- Starting work on the test suite in kie-tests

### Work Plan

- Proof-of-concept with basic arquillian test (X)
- Execute operation
  - Documentation
- Runtime operations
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

- Proof-of-concept
  - done: [here](https://github.com/mrietveld/kie-remote-ws-poc/tree/kie-remote-ws-poc)
- Execute Service
  - Create WSDL
  - Create module with classes generated ( "wsdl-cmd" ) 
  - Implement in kie-services-remote
  - Test
  - Document
- All Other services (process, task, history)
  - Create WSDL
  - Create module with classes generated ( "wsdl" )
  - Implement in kie-services-remote
  - Test
  - Document

### Coordination with other teams

- Documentation
- QE/QA
- Evangelism (Eric)
