</p>    
</p>    
# Compensation

## Compensation Start (catch) event: 
- may ONLY be used for an event subprocess
 
## Compensation Boundary (catch) event: 
#### Meaning:
- purpose: link an activity with its associated compensating activity
  - association used to link it to a single compensating activity

#### Function:
- "catches" the Compensation Event
- \* triggered by a "thrown compensation" TARGETING that activity
- ? can only be triggered *after* the associate activity completes successfullly. 
  - =?> not interupting? 
- if: the attached-to activity
  - has not started
  - is still running when the transaction fails (e.g. when the event is triggered)
  - completes unsuccessfully
- then: the compensating activity must not run

#### Structure:
- it has no outgoing sequence flow

## Compensation End (throw) event: 

#### Meaning:
- aborts the associated Transaction of the Sub-Process.
- indicates that compensation is necessary. 

#### Function:
- If there is *AN* identified activity:
  - the successfully completed Activity will be compensated. 
- If no Activity is identified, *ALL* successfully completed Activities 
  visible from the Compensation End Event are compensated, in reverse order 
  of their Sequence Flows. 

#### Structure:
- Compensated activity/ies MUST be visible from the Compensation End Event 
    (CEE), which means one of: 
  - The CEE is contained in normal flow at the same level of Sub-Process.
  -  The CEE is contained in a Compensation Event Subprocess that is 
      contained in the Subprocess containing the Activity/ies.
  - To be compensated, an Activity MUST 
      - have a boundary Compensation Event 
      -  or contain a Compensation Event Sub-Process.

## Compensation association:    
#### Structure    
- Compensation Association occurs outside the normal flow of the Process and 
   is based upon a Compensation Intermediate Event.
- The target of the Association MUST be marked as a Compensation Activity.

#### Function
- The Compensation Intermediate Event is triggered through the failure of a transaction or a throw Compensation Event.

## Compensation Event Sub-Process
- contained with a process or sub-process
- executed *outside* the normal flow
- can access data that is part of its parent
  - the snapshot of data from when its parent completed
- can recursively trigger compensation for activities contained in its parent

## Compensation Handlers? 
    
</p>    
</p>    
# Cancel

## Cancel (Intermediate) (catch) event: 
 - used(/activated) when the source of the (transaction) failure is within the
   transaction subprocess, *not* after the completion
 - MUST be attached to the boundary of the transactional subprocess
 - may only be used with transactional subprocesses
 - interrupting, like an error
   - always interrupts the activity to which it is attached
 - triggered if: 
   - a Cancel End Event is reached in the transactional subprocess
   - a transaction-protocol "Cancel" message is received while the transaction
     is being executed.
 - meaning identical to Error *except* that before beginning the error handling,
   "Cancel implictly commands compensation". This means: 
   - all successfully completed activities wthin the transaction 
     (that have defined compensating activities) are undone by those
     compensating activities. 
 - once _compensation_ is *complete*, error handling commences by executing the
   exception flow or event subprocess associated with the Cancel event.
 - ALL other types of interrupting boundary events on a transactional subprocess
   abort the transaction *without compensation*.

## Cancel End (catch) Event: 
 - This type of End is used within a Transaction Sub-Process. 
 - Indicates that the Transaction should be cancelled 
 - will trigger a Cancel Intermediate Event attached to the Sub-Process 
   boundary. 
 - Indicates that a TransactionProtocol Cancel Message should be sent to 
   any Entities involved in the Transaction.

</p>    
</p>    
# Transactions and SubProcesses

## Business Transactions / Transactional Subprocesses 
 - A transaction is a Sub-Process that 
   - is supported by a special protocol 
   - that insures that all parties involved have complete agreement 
     that the activity should be completed or cancelled 
 - component ativities must either
   - *ALL* complete successfuly
   - or the subprocess must be restored to its original consistent state.
 - each activity in the transaction executes normally in its turn, but if the
   transaction as a whole fails to comlete (successfully), 
   - the defined compensating activity is executed for *each* of the activities 
     that has already successfully completedly.
 - Transactional Subprocess attributes: 
   - "method" : an attribute that defines the Transaction method used to commit
     or cancel a transaction. It *should* be set to a technology specific URI.
     - http://schemas.xmlsoap.org/ws/2004/10/wsat
     - http://docs.oasis-open.org/ws-tx/wsba/2006/06/AtomicOutcome
 - 3 possible outcomes: 
   _ Sucessful completion: 
     - a normal sequenceFlow that leaves the transactional subprocess
   - Failed completion (cancel): 
     - a (Boundary) Cancel Intermediate Event will direct the flow 
       - *after* the transaction has been rolled back
       - and *after* all compensation has been completed
     - two mechanisms to signal cancellation: 
       - a Cancel End Event is reached
       - a Cancel Message can be received "via the transaciton protocol that is
         supporting the execution of the transactional subprocess
   - Hazard: something went terribly wrong and success or cancel is not possible
     - Error Intermediate Events are used to show Hazards
     - When a hazard happens, the activity is interrupted _without_ compensation
       and the flow will continue from the Error Intermediate Event
 - When each path of a transactional subprocess reaches a non-cancel end event,
   the following happens: 
   1. First, the transaction protocol needs to verify that all of the
   participants have successfuly completed their end of the transaction.
   2. Then the flow will move up to the higher-level process. 
   - If one of the participants "ends up with a problem that causes a Cancel or
     a Hazard", then the flow will move to the appropriate intermediate event,
     even though it apparently finished successufly. 
 - Possible results: 
   - Success
   - Fail (unsuccessful/Cancel)
   - Hazard
