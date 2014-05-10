> [Home](Home) ▸ **Rest API Improvements Page**  
`2014-05-10`

### Overview

There are a lot of medium and minor issues and feature requests with regards to the Remote API.

This page describes the isssues that need to be addressed in 6.1.x.

Among others, see: 
- [BPMSPL-25](https://issues.jboss.org/browse/BPMSPL-25) A "thin" Remote Java API jar
- [JBPM-4178](https://issues.jboss.org/browse/JBPM-4178) REST API: retrieve process definitions

### Goals

General improvements to both the client side and server side Remote API's

#### Primary 6.1 goals
- Thin down client side dependencies as much as possible
- implement process definition operations
- low-hanging fruit improvements

#### Nice-to-have
- JAXB "data-only" module for REST
- more difficult improvements to the Remote API 

### Current Status

May 10th: I've made progress on both the "thin" Remote java API issue and the process definitions issue. 
- JBPM-4178: 95% done, waiting for feedback from GSS to finetune the feature to customer wishes (and to 
  resolve internal discussions over this issue)
  - need to write integration tests in kie-tests
- BPMSPL-25: I've eliminated/excluded as many dependencies as possible, which is 90% of the issue. 
  Adam Baxter (reporter) has brainstormed me and come up with a another approach (let's call it: 
  jaxb "data-only" class generation)

### Work Plan

I need 3-5 more full days for this, including the following, in order of priority: 

- Grab other low-hanging fruit issues from bugzilla's
- Basic integration tests for JBPM-4178
- Double check: run full integration test suite  (2 hours)
- Documentation on process definition feature
- JAXB "data-only" class generation/module

### Tentative schedule

(Need to break this down more.. )

Milestones | Dates | Focus | Deliverable
---------- | ----- | ----- | -----------
Client |      |       |           
Extra Operations |      |       |

### Task Breakdown

- Low-hanging fruit
  - Skim bz's, grab easy issues, implement, test, and document!
- Basic integration tests
  - 1 new test method to add to [kie-wb-tests](https://github.com/droolsjbpm/kie-tests/tree/6.0.x/remote-kie-tests/kie-wb-tests)
  - retrieve process def info, verify, retrieve process def source, verify (beginning, end, sample in middle)
- Double check
  - Run kie-wb-tests on jboss, eap and tomcat (and the new jboss-osgi module)
- Documentatoin
  - Add to community (6.1/master!)
  - Inform docs (Vikram) about updates -- where are 6.1 docs located?
- "data-only" module
  - jaxb2-maven-plugin usage (kie-services-jaxb dep only for plugin?)
    - Create xsd 
    - Generate class defs on the basis of xsd
  - Create kie-wb-tests module to integration test

### Coordination with other teams

- Inform QE
- Add documentation to product docs 
- Add documentation to community docs
