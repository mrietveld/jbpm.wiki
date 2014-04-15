> [Wiki](Home) ▸ **Compensation Page**

### Overview

"Compensation" refers to the behaviour that can be triggered when something goes *wrong* in a
BPMN2 process. The textbook example is the "Travel Booking example" by Falko Menge, 
which can be found [here (pdf)](http://www.omg.org/spec/BPMN/20100601/10-06-02.pdf).

#### "Stackless" refactoring

Part of the challenge is that the jBPM engine is a "stack-based" engine: a process instance
proceeds by calling the method(s) of the subsequent nodes. When a process instance reaches a point
where the process instance must (temporarily or permanently) stop, the last call terminates, and the
(java method) stack is cleared.

Compensation, however, has a number of semantics which make it unique with regards to other
behaviours in BPMN2:
- trigger order
- "saved-state" logic (order of compensation handlers)
- other "meta" logic (transaction integrity, compensation handler can be asynchronously executed)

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

### Goals

Fully implement Compensation in jBPM

### Current Status

I created the basic framework for Compensation for the 6.0 release. However, I wasn't able to 
fully implement Compensation becaues of the challenge posed by implementing save point-related
tasks within the Compensation Scope in the engine. 

At the moment, I'm working on refactoring the engine from "stack-based" to "stackless". 

### Work Plan

- Stackless refactoring
- Persistent compensation
  - Documentation
  - Quickstarts/examples
- Business Transactions
  - Documentation
  - Quickstarts/examples

### Tentative schedule

Milestones | Dates | Focus | Deliverable
---------- | ----- | ----- | -----------
"Stackless" |      |       |           
Persistence |      |       |
Business Transactions |    |

### Task Breakdown


### Coordination with other teams

- Tiho: Designer will have to add the capability for Compensation Handlers, related events
  and Business transactions
- Bob: The Eclipse BPMN2 designer will have to add the same things as Designer
- QE/QA: keep QE/QA as up-to-date as possible to give them a jump on testing this
- Documentation: keep them aware of documentation developments (in community docs) so that they 
  can gradually add them to the product docs
