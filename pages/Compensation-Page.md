> [Home](Home) ▸ **Compensation Page**  
`2014-05-10`

### Overview

"Compensation" refers to the behaviour that can be triggered when something goes *wrong* in a
BPMN2 process. The textbook example is the "Travel Booking example" by Falko Menge, 
which can be found [here (pdf)](http://www.omg.org/spec/BPMN/20100601/10-06-02.pdf).

I have extensive notes on my interpretation of the (BPMN2) spec on Compensation which can be found 
[here](https://github.com/mrietveld/jbpm/wiki/Compensation).

#### "Stackless" refactoring

Part of the challenge is that the jBPM engine is a "stack-based" engine: a process instance
proceeds by calling the method(s) of the subsequent nodes. When a process instance reaches a point
where the process instance must (temporarily or permanently) stop, the last call terminates, and the
(java method) stack is cleared.

Compensation, however, has a number of semantics which make it unique with regards to other
behaviours in BPMN2:
- trigger order
- "saved-state" logic (order of compensation handlers)
- other "meta" logic (transaction integrity, compensation handlers can be asynchronously executed)

In order to implement these, the first step is to refactor the core engine from a "stack-based" 
execution model to a "queue/loop" based model, where the following node is executed by retrieving
it from a queue and executing the node. Execution of a node can lead to more nodes being added
to the "node queue".

Kris's description: 

> The use of the Java stack for state is not ideal, I agree (as it imposes several limits), and 
> could quite easily be changed I believe.  Instead of immediately triggering the next node, we 
> could use more something like micro-commands and add commands to a queue.  The number of 
> micro-command would be very limited I believe (trigger a node basically).  I think it's also 
> something we might have to do, to support something like asynchronous continuatiuons and 
> transaction subprocesses.

"transaction subprocesses" refer to Business Transactions, which are a part of Compensation. 
"asynchronous continuations" are necessary in order to implement asynchronous Compensation
Handlers. 

### Goals

Fully implement Compensation in jBPM, or at least implement the "80% practical/most requested"  
features. 

#### Primary 6.1 goals
- Stackless
- Compensation persistence (this will be late)

#### Nice-to-have
- Business transactions (Aug/Sep)

### Current Status

I created the basic framework for Compensation for the 6.0 release. However, I wasn't able to 
fully implement Compensation becaues of the challenge posed by implementing save point-related
tasks within the Compensation Scope in the engine. 

May 10th: good progress, submited branch to kris to review, expect to be done by the 14th
- risk: kris's may find more things wrong with the approach than I expect)


### Work Plan

- Stackless refactoring
  - Code
  - Tests
- Persistent compensation
  - Code
  - Quickstarts/examples
  - Documentation
- Business Transactions
  - Code
  - Quickstarts/examples
  - Documentation

### Tentative schedule

Milestones                   | Dates  | Focus | Deliverable
---------------------------- | -----  | ----- | -----------
"Stackless"                  | may 14 | stackless refactoring | core engine change, tests, internal documentation
Persistence (code)           | may 22 | compensation persistence | core engine changes, tests
Documentation                |  | compensation documentation | docs, examples
Business Transactions (code) | future ( post 6.1 )|       |

### Task Breakdown

- Stackless
  - The "Stackless" refactoring is a big task, because we're intrinsically changing the structure of the engine. 
    Some of the initial work (and past research) has used this [page](http://www.jroller.com/bobfoster/entry/depth_first_search_with_explicit).
  - 70% of the tests are done (TDD! okay, not really, just expanding regression tests)
- Persistent compensation
  - Code: this will entail modifying the `CompensationScopeInstance` (and related) classes to take advantage of the stackless structure. 
  - Quickstarts: The tests are decent, just need to formalize them into quickstarts. Maybe Eric can help?
  - Documentation: Some of this has already been written but commented out. This will be a couple
    days work.. 
- Business Transactions
  - Code: This is just as big as the other two parts and there's no time for it in 6.1. We'll have
    to further take advantage of the stackless refactoring to do this. I'll have to make sure to get
    lots of feedback from Maciej and Kris.

### Coordination with other teams

- Tiho: Designer will have to add the capability for Compensation Handlers, related events
  and Business transactions
- Bob: The Eclipse BPMN2 designer will have to add the same things as Designer
- QE/QA: keep QE/QA as up-to-date as possible to give them a jump on testing this
- Documentation: keep them aware of documentation developments (in community docs) so that they 
  can gradually add them to the product docs

