# Jenkins Java Project

A simple Java web application for Jenkins CI/CD pipeline demonstration.

## Tech Stack
- **Java 17**
- **Maven 3.9+**
- **JUnit 5** (testing)
- **JaCoCo** (code coverage)
- **Jakarta Servlet API 6.0**

## Project Structure

```
jenkins-java-project/
├── src/
│   ├── main/
│   │   ├── java/com/example/app/
│   │   │   ├── HelloServlet.java
│   │   │   └── HelloService.java
│   │   └── webapp/
│   │       └── index.html
│   └── test/
│       └── java/com/example/app/
│           └── HelloServiceTest.java
├── Jenkinsfile
├── pom.xml
└── README.md
```

## Build & Run Locally

```bash
# Build
mvn clean package

# Run tests
mvn test

# Build + test + coverage
mvn clean verify
```

The WAR file will be generated at `target/jenkins-java-project.war`.

## Jenkins Pipeline Stages

1. **Checkout** — pulls code from Git
2. **Build** — compiles and packages with Maven
3. **Test** — runs JUnit 5 tests
4. **Code Coverage** — generates JaCoCo report
5. **Archive Artifacts** — saves the WAR file
6. **Deploy** — deploys on `master` branch (configure your server)

## Jenkins Setup

1. Create a new **Pipeline** job in Jenkins
2. Set SCM to your Git repository URL
3. Set the script path to `Jenkinsfile`
4. Configure Maven tool named `Maven-3.9` and JDK tool named `JDK-17` in Jenkins Global Tool Configuration
5. Run the pipeline!
