> [Wiki](Home) ▸ [Compensation](Compensation) ▸ **Compenesation Implementation Notes**  
`2013-03-01`

# THIS IS *OUTDATED*

- Activities may not be connected to a Compensation Boundary Event via a sequence flow!
  - This *was* the case but *was* also incorrect!
  - This has been changed so that BPMN2 sequences with this are no longer accepted.    

</p>
- Compensation Start Events and Compensation Boundary Events
  - These events catch thrown or broadcast Compensation Events
      - (A thrown Compensation Event is always specific)
  - When Compensation Start/Boundary Events are processed by the parser, then:
      - A `BroadcastEventTypeFilter` is added.
          - For Start Events, it will listen for "Compensate-" + &lt;Event Sub Process Node&gt;.id
          - For Boundary Events, it will listen for "Compensate-" + &lt;Node Attached To Boundary Event Node&gt;.id
      - `BroadcastEventTypeFilter` extends `EventTypeFilter`
          - The `acceptsEvent(String type, Object event)` method returns true for a `type` that is a prefix in the `BroadcastEventTypeFilter`'s type. 
          - For example, if `this.type` is "asdf-one", then `acceptsEvent(...)` will return true for "asdf-".

