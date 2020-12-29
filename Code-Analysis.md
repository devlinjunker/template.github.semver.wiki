
# Overview
Code Analysis is the process of debugging and catching errors by examining the source code of an application. Aside from tests and code reviews, it is one of the most useful tools for catching errors before/as you deploy. 

The [Core Infrastructure Initiative Criteria](https://bestpractices.coreinfrastructure.org/en/criteria/0#0.static_analysis) require you implement at least Static Code Analysis tools and recommends Dynamic Code Analysis

## Static
Static code analysis examines the source code before the application is running. This checks if the code passes defined rules or has any commonly recognized patterns that typically result in errors. These can common provide "coverage reports" that can be used to measure any changes caused by the changes

### Tools
List of Static Code Analysis Tools: 
- https://en.wikipedia.org/wiki/List_of_tools_for_static_code_analysis
- https://github.com/analysis-tools-dev/static-analysis
- [Github Dependabot](../network/alerts)
- [Github CodeQL](../security/code-scanning)

## Dynamic
Dynamic code analysis examines the source code before or after it has run. These need to be implemented in or around your application to catch/log and analyze errors. These can be very useful in production applications to help debug any user facing errors as they typically attempt to answer what/when/why something happens.

### Tools
- [Kibana APM](https://github.com/elastic/apm-contrib)

# How To Enable Code Analysis
Enabling Code Analysis usually requires configuration of the processes you want to use for analysis and the files that you want to cover. For each process this will probably require a bespoke setup, so these can be anywhere from simple to complicated to set up.

## Other Static Analyzers
- ESLint/PrettierJS
- FlowJS/Typescript
- Copy Paste Detectors (CPD)

# Other Cloud Options (Free for OSS)
- SonarCloud
- LGTM (Looks Good To Me)