Notes on the stackless implementation

At the moment, an example of the current stack is this: 

    RuleFlowProcessInstance.internalStart(String) line: 35
    > NodeInstanceImpl.trigger(NodeInstance, String) line: 155
      > StartNodeInstance.internalTrigger(NodeInstance, String) line: 43
        > StartNodeInstance.triggerCompleted() line: 66
          > StartNodeInstance(NodeInstanceImpl).triggerCompleted(String, boolean) line: 296
            > StartNodeInstance(NodeInstanceImpl).triggerNodeInstance(NodeInstance, String) line: 337
              > SplitInstance(NodeInstanceImpl).trigger(NodeInstance, String) line: 155
                > SplitInstance.internalTrigger(NodeInstance, String) line: 63
                  > SplitInstance.executeStrategy(Split, String) line: 117
                    > SplitInstance(NodeInstanceImpl).triggerConnection(Connection) line: 352
                      > SplitInstance(NodeInstanceImpl).triggerNodeInstance(NodeInstance, String) line: 327
                        > ActionNodeInstance(NodeInstanceImpl.trigger(NodeInstance, String) line: 155
                          > ActionNodeInstance.internalTrigger(NodeInstance, String) line: 57
                            > ActionNodeInstance.triggerCompleted() line: 61
                              > ActionNodeInstance(NodeInstanceImpl).triggerCompleted(String, boolean) line: 296
                                > ActionNodeInstance(NodeInstanceImpl).triggerNodeInstance(NodeInstance, String) line: 337
                                  > ActionNodeInstance(NodeInstanceImpl).trigger(NodeInstance, String) line: 155

It looks like the best place to "snip" the stack is at the end of `NodeInstanceImpl.triggerCompleted(String, boolean)`. 

That method would then return an instance of the `NodeInstance` that would normally be triggered
(in-stack).

The first "loop" of the process becomes this: 

    RuleFlowProcessInstance.internalStart(String) line: 35
    > NodeInstanceImpl.trigger(NodeInstance, String) line: 155
      > StartNodeInstance.internalTrigger(NodeInstance, String) line: 43
        > StartNodeInstance.triggerCompleted() line: 66
          > StartNodeInstance(NodeInstanceImpl).triggerCompleted(String, boolean) line: 296
            > StartNodeInstance(NodeInstanceImpl).triggerNodeInstance(NodeInstance, String) line: 337

After which we get this: 

    > SplitInstance(NodeInstanceImpl).trigger(NodeInstance, String) line: 155
      > SplitInstance.internalTrigger(NodeInstance, String) line: 63
        > SplitInstance.executeStrategy(Split, String) line: 117
          > SplitInstance(NodeInstanceImpl).triggerConnection(Connection) line: 352
            > SplitInstance(NodeInstanceImpl).triggerNodeInstance(NodeInstance, String) line: 327

And then this:

    > ActionNodeInstance(NodeInstanceImpl.trigger(NodeInstance, String) line: 155
      > ActionNodeInstance.internalTrigger(NodeInstance, String) line: 57
        > ActionNodeInstance.triggerCompleted() line: 61
          > ActionNodeInstance(NodeInstanceImpl).triggerCompleted(String, boolean) line: 296
            > ActionNodeInstance(NodeInstanceImpl).triggerNodeInstance(NodeInstance, String) line: 337
              > ActionNodeInstance(NodeInstanceImpl).trigger(NodeInstance, String) line: 155

There are a number of challenges though: 

Both the "jbpm.enable.multi.con" code (NodeInstanceImpl) and the SplitInstance code share the
  following code:   

    if ( !found ) {
      for ( final Iterator<Connection> iterator = outgoing.iterator(); iterator.hasNext(); ) {
            final Connection connection = (Connection) iterator.next();
            ConstraintEvaluator constraint = (ConstraintEvaluator) split.getConstraint( connection );
            if ( constraint != null && constraint.isDefault() || split.isDefault(connection)) {
              triggerConnection(connection);
              found = true;
                break;
            }
        }
    }
    if ( !found ) {
        throw new IllegalArgumentException( "OR split could not find at least one valid outgoing connection for split " + getSplit().getName() );
    }     

This is code that happens *after* where we would have a return. 
