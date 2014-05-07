Notes on the stackless implementation

At the moment, an example of the current stack is this: 

    RuleFlowProcessInstance.internalStart(String) line: 35	
    > NodeInstanceImpl.trigger(NodeInstance, String) line: 155	
      > StartNodeInstance.internalTrigger(NodeInstance, String) line: 43	
        > StartNodeInstance.triggerCompleted() line: 66	
          > NodeInstanceImpl.triggerCompleted(String, boolean) line: 296	
            > NodeInstanceImpl.triggerNodeInstance(NodeInstance, String) line: 337	
              > NodeInstanceImpl.trigger(NodeInstance, String) line: 155	
                > SplitInstance.internalTrigger(NodeInstance, String) line: 63	
                  > SplitInstance.executeStrategy(Split, String) line: 117	
                    > NodeInstanceImpl.triggerConnection(Connection) line: 352	
                      > NodeInstanceImpl.triggerNodeInstance(NodeInstance, String) line: 327	
                        > NodeInstanceImpl.trigger(NodeInstance, String) line: 155	
                          > ActionNodeInstance.internalTrigger(NodeInstance, String) line: 57	
                            > ActionNodeInstance.triggerCompleted() line: 61	
                              > NodeInstanceImpl.triggerCompleted(String, boolean) line: 296	
                                > NodeInstanceImpl.triggerNodeInstance(NodeInstance, String) line: 337	
                                  > NodeInstanceImpl.trigger(NodeInstance, String) line: 155	

It looks like the best place to "snip" the stack is at the end of `NodeInstanceImpl.triggerCompleted(String, boolean)`. 

That method would then return an instance of the `NodeInstance` that would normally be triggered
(in-stack).

The first "loop" of the process becomes this: 

    RuleFlowProcessInstance.internalStart(String) line: 35	
    > NodeInstanceImpl.trigger(NodeInstance, String) line: 155	
      > StartNodeInstance.internalTrigger(NodeInstance, String) line: 43	
        > StartNodeInstance.triggerCompleted() line: 66	
    *     > NodeInstanceImpl.triggerCompleted(String, boolean) line: 296	

After which we get this: 

    > NodeInstanceImpl.triggerNodeInstance(NodeInstance, String) line: 337	
      > NodeInstanceImpl.trigger(NodeInstance, String) line: 155	
        > SplitInstance.internalTrigger(NodeInstance, String) line: 63	
          > SplitInstance.executeStrategy(Split, String) line: 117	
            > NodeInstanceImpl.triggerConnection(Connection) line: 352	
              > NodeInstanceImpl.triggerNodeInstance(NodeInstance, String) line: 327	
                > NodeInstanceImpl.trigger(NodeInstance, String) line: 155	
                  > ActionNodeInstance.internalTrigger(NodeInstance, String) line: 57	
                    > ActionNodeInstance.triggerCompleted() line: 61	
    *                 > NodeInstanceImpl.triggerCompleted(String, boolean) line: 296	

As a first refactor step, the `NodeInstanceImpl.triggerCompleted(String, boolean)` will
return a `Map<org.jbpm.workflow.instance.NodeInstance, String>` that the "process instance loop"
will then process. 

The psuedo code for the process instance loop will look like this: 

- trigger `start node` 
    - returns a  `Map<NodeInstance, String>` (The `String` is the (Connection) `ToType`/Connection string. 
- Add the `Map<NodeInstance, String>` to the queue
- Check the process instance status (terminate)
- trigger the next node in the queue

There are a number of challenges though: 

- Both the "jbpm.enable.multi.con" code (NodeInstanceImpl) and the SplitInstance code share the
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
