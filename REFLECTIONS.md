# Reflections
These are notes for personal use, to reflect on what I learned with this project and where I want to go next.

### Q & A

- Question 1: What did you already know going into this project?
    - Object-Oriented Programming
    - Data Structures & Algorithms
    - Java
    - MySQL
- Question 2: What did you aim to *learn* with this project?
  - Docker
  - JDBC
  - Maven/ Building in IntelliJ IDEA
- Question 3: For each new technology, name two things you learned
  - Docker
    - Pushing to DockerHub allows the sharing of Docker images
    - You can make a compose.override.yaml to test Docker images locally instead of needing to push to DockerHub every time
  - JDBC
    - PreparedStatements can be used for *preparing* SQL queries, rather than performing tedious String concatenation. This also helps prevent SQL injection.
    - System.getenv() is a useful method for retrieving login credentials from the .env file, rather than making that info public
  - Maven/ IDEA
    - Dependencies are found and managed in the pom.xml file, or Project Object Model
    - Projects have unique coordinates which consist of groupId, artifactId, and version
      - groupId: identifies the developer or team behind the project (often in reverse domain order)
      - artifactId: the project name itself
      - version: project version
- Question 4: What do you want to learn with your next project?
  - Spring Boot Framework
  - Building REST APIs
