Merritt uses [Maven](https://maven.apache.org/) for project configuration
and dependency management, and [Jenkins](https://jenkins.io/) as a build
server. Source code is stored in public (open) git repositories.

Deployment specific configuration values are retrieved using the [AWS System Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html).

The UC3 development team has created a Java library and a Ruby Gem to standardize access to runtime configuration values.  More information can be found [here](https://github.com/CDLUC3/uc3-ssm).

