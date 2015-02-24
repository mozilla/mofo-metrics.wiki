Welcome to the mofo-metrics wiki!

## Metrics Checklists:

To use these checklists, copy and paste them into github issues.

### Metrics Requirements Checklist (Project Kick-off)

```
### Metrics Requirements Checklist (Project Kick-off)

- [ ] We **need** to be able to count/measure:
 * *Answer here*
 * *Answer here*

- [ ] We **would like** to be able to count/measure:
 * *Answer here*
 * *Answer here*

- [ ] We have investigated (or asked Adam) which of these items are already being measured, and which need new 'instrumentation'
 * *Interactions/outcomes to instrument*
 * *Interactions/outcomes to instrument*

- [ ] Where new 'instrumentation' is required ticket(s) have been filed for the build phase
 * *Link to ticket(s)*

- [ ] We have decided on the level of reporting needed, on a scale of: '_Ask Adam two weeks later how it went_' to '_We need a realtime dashboard and my phone to ring if this number changes by more than half a percentage point_'
 * *Reporting requirements are...*

- [ ] Decide what 'success looks like' by setting goals for the numbers you want to track
 * *We hope to X new Ys...*

- [ ] If you are planning to run A/B tests or similar, please briefly outline the testing strategy. 
 * *We are planning to test...*
```

### Metrics checklist (Pre-flight)

```
### Metrics checklist (Pre-flight)

- [ ] All the requirements from the kickoff checklist have been implemented (include link to kickoff ticket)
- [ ] Basic Goggle Analytics (GA) pageview tracking is present
- [ ] GA is using the correct account ID for the domain where this project is hosted
- [ ] GA pageview and event data is showing up in the realtime reports when tested in staging environment
- [ ] If conversion goals are being tracked, these have been configured in GA
- [ ] If required, custom GA events tracking is present
- [ ] If required, Optimizely standard tag is present
- [ ] If required, Optimizely conversion goals have been instrumented
- [ ] If required, reporting is ready
```