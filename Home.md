Welcome to the activiti-process-assertions wiki!

## Release plan
These are the planned tasks/features for upcoming releases.

### 0.4.0 (next release)
* Add configuration: Support for Locale setting [[#7](https://github.com/tiesebarrell/activiti-process-assertions/issues/7)], Support for EngineServices [[#6](https://github.com/tiesebarrell/activiti-process-assertions/issues/6)], Update documentation [[#9](https://github.com/tiesebarrell/activiti-process-assertions/issues/9)]
* Preparation for release to Central

### 0.5.0
* New assertion: assertHistoricProcessVariableLatestValueEquals [[#8](https://github.com/tiesebarrell/activiti-process-assertions/issues/8)]
* Solve issue with NPE in ProcessAssert.getConfiguration() [[#10](https://github.com/tiesebarrell/activiti-process-assertions/issues/10)]. Adjust documentation that ProcessAssertConfiguration is no longer required, only if the EngineServices cannot be automatically detected.
* Code quality configuration and walkthrough
* Add missing Javadoc to several classes, a.o. LogMessages

### 0.6.0
* Configure release build

### Unscheduled
* Account for process or task suspension [[#3](https://github.com/tiesebarrell/activiti-process-assertions/issues/3)]
* Reduce dependency on JUnit [[#5](https://github.com/tiesebarrell/activiti-process-assertions/issues/5)]
* Consider Hamcrest matchers and multiple errors per case: http://www.slideshare.net/wakaleo/junit-kung-fu-getting-more-out-of-your-unit-tests. Start with internal use then expose externally

