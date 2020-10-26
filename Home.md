# Welcome to the systemtests wiki!

## ! ! ! ! ! ! ! !
## [! HEAVY WIP !]
## ! ! ! ! ! ! ! !

- TODO: Quick start - how to set up your system to work on systemtests
- TODO: Explanation of each systest module:
  - General testing procedure
  - Using systemtests from outside repositories
  - Logging and storing test results
- TODO: Tips and tricks for handling systemtests



This repository fulfills a variety of functions revolving around testing preCICE and its auxillary modules in different environments.

Roughly outlined, these functions are:

- Chronologically checking the integrity of preCICE and preCICE-adjacent code. This involves testing installations of preCICE, preCICE-adapters and selected tutorials from precice/tutorials.  by building them from source using Docker images. After a successful build the respective image is then uploaded to DockerHub for public use. These finished images are also involved in later tests/builds (e.g. pulling a Docker image of preCICE from DockerHub to use as baseimage when building an adapter from source).

- Providing a method to trigger from other preCICE repositories (namely those developing adapters) in order to trigger tests specifically checking the integrity of the adapter.

- Logging results and storing debug output by pushing them to the repository `precice_st_output`. (This is subject to be replaced with a fitting storage mechanism in the future).


The repository uses a combination of Docker, Python, and Bash scripts to set up and validate preCICE installations and tests. The execution of the tests themselves is done by launching build jobs on TravisCI, though this is subject to change in the future (possibly migrating to GitLabCI).
