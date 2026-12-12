# SonarQube

SonarQube is an open-source platform for **continuous testing of code quality**. Static code analysis is performed by Sonar, which results in a detailed report of bugs, code smells, vulnerabilities, and code duplications.

> [Software build — Wikipedia](https://en.wikipedia.org/wiki/Software_build)\
> Seven axes of code quality: comments, unit tests, duplication, complexity, coding rules, potential bugs and architecture & design

[Technical debt — Wikipedia](https://en.wikipedia.org/wiki/Technical_debt)

Benefits:

* Detects and alerts
* Sustainability
* Raise quality
* Sharpen skills
* Scalability
* Continiuous code quality management

SonarQube analyses source code using static code analysis, code coverage, and unit tests over time.

The SonarQube platform consists of four components: analyzers, a server, plugins, and databases.

#### SonarScanners <a href="#b959" id="b959"></a>

One or more SonarScanners running on your Build / Continuous Integration servers to analyze projects

#### SonarQube Database <a href="#id-2646" id="id-2646"></a>

* configuration of the SonarQube instance (security, plugins, settings, etc.)
* quality snapshots of projects, views, etc.

#### Docker Compose file <a href="#id-498c" id="id-498c"></a>

[docker-sonarqube/example-compose-files/sq-with-postgres/docker-compose.yml at master · SonarSource/docker-sonarqube](https://github.com/SonarSource/docker-sonarqube/blob/master/example-compose-files/sq-with-postgres/docker-compose.yml)



<br>
