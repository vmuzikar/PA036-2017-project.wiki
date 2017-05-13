# Infrastructure
Author: Peter Stanko

## Basic info
* Programming languages:
  * Execution part: **Bash** - for orchestration and workflow
  * HammerDB scripting: **TCL** - for Database creation and performance tests
  * Database: **SQL** - for definition of policies and triggers, simple perf. tests
* Database:
  * Dockerized Postgres: ``docker pull postgres:latest``
* Performance Tool:
  * **HammerDB** - TPC-C schema and performance tests

## Phases:
### Initialization
* Docker cleanup, pull and start (optional)
* Initialization of database - 2 possible ways - from SQL dump or using initialization scripts
### Scenario modification
* Run scripts with definition of policies or triggers and views
### Test execution
* Run scripts that will execute tests on database and report results


## Links