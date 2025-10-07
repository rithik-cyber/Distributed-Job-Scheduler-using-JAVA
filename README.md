
# Distributed Job Scheduler

A multi-threaded job scheduling system built in Java using Spring Boot and MySQL. Designed to execute background tasks concurrently with dynamic priority management and robust monitoring.

## Features
- Multi-threaded scheduler to run jobs concurrently with dynamic priority assignment.
- RESTful APIs for job submission, status tracking, and management.
- Dockerized deployment with Jenkins CI/CD for automated builds and scalable testing.
- Optimized CPU utilization and reduced thread blocking using producer-consumer patterns.

## Tech Stack
- **Languages:** Java 11
- **Frameworks:** Spring Boot
- **Database:** MySQL
- **DevOps:** Docker, Jenkins
- **Tools:** Git, Maven

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/Distributed-Job-Scheduler.git


Configure MySQL database and update application.properties.

Build and run using Maven:

mvn clean install
mvn spring-boot:run


Access API endpoints at http://localhost:8080/api/jobs.
