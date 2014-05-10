> [Wiki](Home) ▸ **Rest API Improvements Page**

### Overview

There are a lot of medium and minor issues and feature requests with regards to the Remote API.

This page describes the isssues that need to be addressed in 6.1.x.

Among others, see: 
- [BPMSPL-25](https://issues.jboss.org/browse/BPMSPL-25) A "thin" Remote Java API jar
- [JBPM-4178](https://issues.jboss.org/browse/JBPM-4178) REST API: retrieve process definitions

### Goals

General improvements to both the client side and server side Remote API's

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

- Grab other low-lying fruit from bugzilla's
- Basic integration tests for JBPM-4178
- Double check: run full integration test suite  (2 hours)
- Documentation on process definition feature
- JAXB "data-only" class generation/module

### Tentative schedule

Milestones | Dates | Focus | Deliverable
---------- | ----- | ----- | -----------
Client |      |       |           
Extra Operations |      |       |

### Task Breakdown

See Work Plan

### Coordination with other teams

- Inform QE
- Add documentation to product docs 
- Add documentation to community docs
