> [Wiki](Home) ▸ [Stackless 1-Pager](Stackless-Page) ▸ **Stackless Implementaiton Notes**  
`2014-05-09`

## Notes on the stackless implementation

### Questions

- Mario: what does the `isMarshallable()` method of the the `PropagationEntry` instance actually
  mean?
  - I might need to marshall node instances?
- Mario: how should we/I use the propagation queue? 
  - A: add node instance triggers and let them be executed? (But that grows the stack.. )
  - B: add a process instance trigger? 


### Stack trace

At the moment, an example of the current stack is this: 

    RuleFlowProcessInstance.internalStart(String) line: 35

    * > NodeInstanceImpl.trigger(NodeInstance, String) line: 155
    > StartNodeInstance.internalTrigger(NodeInstance, String) line: 43
    > StartNodeInstance.triggerCompleted() line: 66
    > StartNodeInstance(NodeInstanceImpl).triggerCompleted(String, boolean) line: 296
    * > StartNodeInstance(NodeInstanceImpl).triggerNodeInstance(NodeInstance, String) line: 337

    * > SplitInstance(NodeInstanceImpl).trigger(NodeInstance, String) line: 155
    > SplitInstance.internalTrigger(NodeInstance, String) line: 63
    > SplitInstance.executeStrategy(Split, String) line: 117
    > SplitInstance(NodeInstanceImpl).triggerConnection(Connection) line: 352
    * > SplitInstance(NodeInstanceImpl).triggerNodeInstance(NodeInstance, String) line: 327

    * > ActionNodeInstance(NodeInstanceImpl.trigger(NodeInstance, String) line: 155
    > ActionNodeInstance.internalTrigger(NodeInstance, String) line: 57
    > ActionNodeInstance.triggerCompleted() line: 61
    > ActionNodeInstance(NodeInstanceImpl).triggerCompleted(String, boolean) line: 296
    * > ActionNodeInstance(NodeInstanceImpl).triggerNodeInstance(NodeInstance, String) line: 337

It looks like the best place to "snip" the stack is between 

    `NodeInstanceImpl.triggerNodeInstance(NodeInstance, String)`

 and 

    `NodeInstanceImpl.trigger(NodeInstance, String)` methods. 

### Stack trace

The `NodeInstanceImpl.triggerNodeInstance(NodeInstance, String)` method then returns the information 
(next `NodeInstance`, connection type `String`) that is then used in the next 'loop' to trigger 
that node instance. 

The first "loop" of the process becomes this: 

    RuleFlowProcessInstance.internalStart(String) line: 35
    > NodeInstanceImpl.trigger(NodeInstance, String) line: 155
      > StartNodeInstance.internalTrigger(NodeInstance, String) line: 43
        > StartNodeInstance.triggerCompleted() line: 66
          > StartNodeInstance(NodeInstanceImpl).triggerCompleted(String, boolean) line: 296
            > StartNodeInstance(NodeInstanceImpl).triggerNodeInstance(NodeInstance, String) line: 337

The `NodeInstance` argument in the last `triggerNodeInstance(NodeInstance, String)` method is 
a `SplitInstance` node instance. We use that information to trigger the following node instance,
which is then run as follow this (the `NodeInstance` argument here is the previous node instance,
the `StartNodeInstance` node instance. 

    > SplitInstance(NodeInstanceImpl).trigger(NodeInstance, String) line: 155
      > SplitInstance.internalTrigger(NodeInstance, String) line: 63
        > SplitInstance.executeStrategy(Split, String) line: 117
          > SplitInstance(NodeInstanceImpl).triggerConnection(Connection) line: 352
            > SplitInstance(NodeInstanceImpl).triggerNodeInstance(NodeInstance, String) line: 327

And so on:

    > ActionNodeInstance(NodeInstanceImpl.trigger(NodeInstance, String) line: 155
      > ActionNodeInstance.internalTrigger(NodeInstance, String) line: 57
        > ActionNodeInstance.triggerCompleted() line: 61
          > ActionNodeInstance(NodeInstanceImpl).triggerCompleted(String, boolean) line: 296
            > ActionNodeInstance(NodeInstanceImpl).triggerNodeInstance(NodeInstance, String) line: 337

### Check list

### Issues

- Making sure all NodeInstance's do both recursive and queue-based
  - [x] Single-threaded vs multi-threaded implementations [: We leave this to the propagation queue]
- Marshalling / Save Points
- Make sure that this solution supports Compensation

#### Node Instances: 

- [ ] ActionNodeInstance
- [ ] StartNodeInstance
- [ ] EndNodeInstance

- [ ] ThrowLinkNodeInstance
- [ ] CatchLinkNodeInstance

- [ ] FaultNodeInstance

- [ ] SplitInstance
- [ ] JoinInstance

- [ ] ExtendedNodeInstanceImpl

  - [ ] EventNodeInstance
    - [ ] AsyncEventNodeInstance
    - [ ] BoundaryEventNodeInstance

  - [ ] StateBasedNodeInstance
    - [ ] CompositeNodeInstance
      - [ ] CompositeNodeStartInstance
      - [ ] CompositeNodeEndInstance
      - [ ] CompositeContextNodeInstance

        - [ ] DynamicNodeInstance
        - [ ] EventSubProcessNodeInstance

        - [ ] ForEachNodeInstance
          - [ ] ForEachJoinNodeInstance
          - [ ] ForEachSplitNodeInstance
        - [ ] StateNodeInstance

      - [ ] MilestoneNodeInstance
      - [ ] RuleSetNodeInstance
      - [ ] SubProcessNodeInstance
      - [ ] TimerNodeInstance

      - [ ] WorkItemNodeInstance
        - [ ] HumanTaskNodeInstance
