Merritt uses [Maven](https://maven.apache.org/) for project configuration
and dependency management, and [Jenkins](https://jenkins.io/) as a build
server. Source code is stored in public (open) git repositories, while
private (closed) repositories are used for configuration information with
security requirements (e.g. database passwords).

The build process uses the configuration files in the private repositories
to produce a configuration JAR, which is incorporated into the WAR built
from the public source code.

(click image to view [full size](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-maven-jenkins-1440.png); or download [PDF](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/Merritt-Maven-Jenkins.pdf))

[![Merritt Build Process](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-maven-jenkins-1440.png)](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-maven-jenkins-1440.png)
