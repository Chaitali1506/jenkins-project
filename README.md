# Real-Time Weather Monitoring System

![Weather Monitoring System Architecture](weather-devsecops-architecture.png.png)

## Project Overview

The Real-Time Weather Monitoring System is a Java-based web application developed using Spring Boot and MySQL. It integrates with the OpenWeatherMap API to retrieve real-time weather information, monitor weather conditions, and maintain historical weather records.

The application provides a centralized dashboard to display current weather conditions, daily summaries, five-day forecasts, and historical weather trends. It also supports threshold-based weather alerts and email notifications.

The application is containerized using Docker and Docker Compose, with Jenkins CI/CD automation for streamlined application build and deployment.

## Key Features

- **Real-Time Weather Monitoring:** Fetches current weather information using the OpenWeatherMap API.
- **Automated Data Collection:** Collects and stores weather readings at regular intervals.
- **Daily Weather Summaries:** Generates daily summaries including minimum and maximum temperature, humidity, and wind speed.
- **Five-Day Weather Forecast:** Displays forecast information for selected cities.
- **Historical Weather Data:** Maintains historical records using collected weather readings stored in MySQL.
- **Custom Weather Alerts:** Supports alerts based on configured temperature, humidity, and wind-speed thresholds.
- **Data Visualization:** Displays weather trends through charts and dashboard visualizations.
- **Email Notifications:** Sends email notifications for configured weather alerts.
- **REST API Integration:** Provides endpoints for accessing weather summaries, forecasts, and historical information.
- **Docker Deployment:** Supports containerized application deployment using Docker and Docker Compose.
- **Jenkins CI/CD:** Automates the application build and deployment workflow.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java 21 |
| Backend Framework | Spring Boot 3.4 |
| Backend Development | Spring Web, Spring Data JPA |
| Database | MySQL |
| ORM | Hibernate / JPA |
| Frontend | Thymeleaf, HTML, CSS |
| External API | OpenWeatherMap API |
| Build Tool | Maven |
| Email Service | Spring Boot Starter Mail |
| Testing | JUnit 5, Mockito |
| CI/CD | Jenkins |
| Containerization | Docker, Docker Compose |
| API Testing | Postman |
| IDE | IntelliJ IDEA |

## Application Architecture

The application follows a layered architecture:

1. **Frontend Layer:** Provides the weather dashboard and user interface.
2. **Controller Layer:** Handles incoming HTTP requests and API endpoints.
3. **Service Layer:** Implements weather data processing and business logic.
4. **Repository Layer:** Manages database operations using Spring Data JPA.
5. **Database Layer:** Stores weather readings and historical records.
6. **External API Integration:** Retrieves real-time weather information from OpenWeatherMap.

### Application Workflow

User → Weather Dashboard → Spring Boot Backend → OpenWeatherMap API → MySQL Database → Weather Reports and Visualizations.

## Jenkins CI/CD Pipeline

Jenkins is used to automate the build and deployment process of the Weather Monitoring System.

### Pipeline Workflow

GitHub → Jenkins → Maven Build → Docker Image Build → Docker Compose Deployment → Running Application.

### Pipeline Stages

1. **Source Code Checkout:** Retrieves the latest application source code from GitHub.
2. **Maven Build:** Builds the Spring Boot application using Maven.
3. **Docker Image Build:** Packages the application into a Docker image.
4. **Docker Compose Deployment:** Deploys the application services using Docker Compose.

## Docker Deployment

Docker is used to package the application and its required services into containers.

Docker Compose helps manage the application and database services through a single configuration file.

Useful commands:

```bash
docker compose up --build -d
docker compose ps
docker compose logs -f
docker compose down
```

## Database Management

MySQL is used to store weather readings and historical information.

The application uses Spring Data JPA for database interaction and persistence management.

## REST API Endpoints

The application provides the following endpoints:

| Functionality | Endpoint |
|---|---|
| Daily Weather Summary | `GET /weather/dailySummary?cdate={date}` |
| Weather Forecast | `GET /weather/forecast?city={city}` |
| Historical Weather Data | `GET /api/weather/historyData?city={city}&date={date}` |

API testing and documentation:

[Postman API Documentation](https://documenter.getpostman.com/view/39266668/2sAY4si3rh)

## Historical Weather Data Approach

The free OpenWeatherMap API plan used in this project does not provide historical weather data retrieval.

To address this limitation, the application periodically collects real-time weather readings and stores them in MySQL.

The stored readings are used to generate daily summaries and historical weather trends. As more readings are collected, the dashboard can provide more comprehensive historical information.

## Prerequisites

- Java Development Kit 21
- Maven
- MySQL
- Docker
- Docker Compose
- Jenkins
- OpenWeatherMap API Key
- IntelliJ IDEA (Recommended)

## How to Run the Application

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd weather-monitoring-system
```

### 2. Create MySQL Database

```sql
CREATE DATABASE weather_monitoring;
```

### 3. Configure Database Properties

Update `src/main/resources/application.properties` with your database credentials and API configuration.

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/weather_monitoring
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

Configure the OpenWeatherMap API key and email settings using the property names expected by the application.

Do not commit passwords, API keys, or other sensitive credentials to GitHub.

### 4. Build the Application

```bash
mvn clean package
```

### 5. Run the Application

```bash
mvn spring-boot:run
```

### 6. Access the Dashboard

```text
http://localhost:8080/dashboard/dailySummary
http://localhost:8080/dashboard/weatherForecast
http://localhost:8080/dashboard/historicalData
```

### 7. Run Using Docker Compose

```bash
docker compose up --build -d
```

## Testing

The project includes testing dependencies such as:

- JUnit Jupiter
- Mockito
- Spring Boot Test

Run tests using:

```bash
mvn test
```

Note: Verify the Maven Surefire configuration before running tests. The supplied `pom.xml` currently contains `<skipTests>true</skipTests>`.

## Learning Outcomes

Through this project, I gained practical experience in:

- Java 21 and Spring Boot application development.
- REST API integration using OpenWeatherMap.
- Database management using MySQL and Spring Data JPA.
- Building dashboard-based web applications.
- Weather data collection and historical data processing.
- Docker containerization and Docker Compose.
- Jenkins CI/CD pipeline automation.
- Application build and deployment workflows.

## Author

**Chaitali Kale**

Aspiring DevOps Engineer | Java | Spring Boot | Jenkins | Docker | AWS
