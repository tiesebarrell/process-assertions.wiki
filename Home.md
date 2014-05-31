Welcome to the Process Assertions wiki!

## Release plan
These are the planned tasks/features for upcoming releases.

### 0.6.0 (next release)
* 2 new assertions from list, TBD
 * assertExecutionInActivityId (for async servicetasks, "an" execution, not exclusive)
 * assertTaskUncompletedAndAssignedToUser
 * assertTaskUncompletedAndUnassigned
* (internal) Use Hamcrest matchers and multiple errors per case: http://www.slideshare.net/wakaleo/junit-kung-fu-getting-more-out-of-your-unit-tests. Start with internal use then expose externally
* (internal) Configure release build

### 0.7.0
* Reduce dependency on JUnit [[#5](https://github.com/tiesebarrell/process-assertions/issues/5)]


### Unscheduled
* Account for process or task suspension [[#3](https://github.com/tiesebarrell/process-assertions/issues/3)]

