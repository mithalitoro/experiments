Experiments

## Project Name
Spring PetClinic

## Experiment 1: GitHub and Maven Build

**Objective:** To clone a GitHub repository, install dependencies, build the project and run it locally.

**Tools Used:**
- Git
- GitHub
- Java JDK 21
- Maven
- Spring Boot

**Steps Performed:**
1. Installed Git.
2. Cloned the Spring PetClinic repository from GitHub.
3. Installed project dependencies using Maven.
4. Built the project successfully.
5. Ran the application locally.
6. Accessed the application using `http://localhost:8080`.

**Result:** The project was built successfully and the Spring PetClinic application ran locally.

## Experiment 2: Jenkins CI Pipeline

**Objective:** To automate the project build and verification process using Jenkins.

**Tools Used:**
- Jenkins 2.580.3
- Java JDK 21
- GitHub
- Maven

**Steps Performed:**
1. Installed and configured Jenkins.
2. Created a Pipeline job named `Spring-PetClinic-Build`.
3. Connected the pipeline to the GitHub repository.
4. Added stages to clone the repository and build the project.
5. Executed the pipeline.
6. Verified the successful build.

**Result:** The Jenkins pipeline executed successfully.

## Repository Files
- `pom.xml` – Maven project configuration.
- `src/` – Project source code.
- `mvnw` – Maven wrapper for Linux/macOS.
- `mvnw.cmd` – Maven wrapper for Windows.
- `Jenkinsfile` – Jenkins pipeline script.
- `README.md` – Experiment documentation.

## Conclusion
Both experiments were completed successfully using Git, GitHub, Maven and Jenkins.