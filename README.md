# 🛒 Opencart Automation Framework (Hybrid - Selenium + BDD)

![Java](https://img.shields.io/badge/Java-11-orange)
![Selenium](https://img.shields.io/badge/Selenium-4-green)
![TestNG](https://img.shields.io/badge/TestNG-blue)
![Docker](https://img.shields.io/badge/Docker-enabled-blue)
![Jenkins](https://img.shields.io/badge/CI/CD-Jenkins-red)

---

## 📌 Project Overview

A scalable and enterprise-grade **Hybrid Test Automation Framework** designed for testing an **Opencart E-commerce Application**.

This framework integrates **Selenium WebDriver, TestNG, and Cucumber (BDD)** with modern DevOps practices like **Dockerized Selenium Grid** and **Jenkins CI/CD pipelines**, enabling robust, parallel, and maintainable test execution.

---

## 🛠 Tech Stack

| Category            | Tools & Technologies |
|--------------------|--------------------|
| Language           | Java 11 |
| Automation         | Selenium WebDriver |
| Test Framework     | TestNG |
| BDD                | Cucumber (Gherkin) |
| Build Tool         | Maven |
| Logging            | Log4j2 |
| Reporting          | Extent Reports |
| Parallel Execution | Selenium Grid |
| Containerization   | Docker |
| CI/CD              | Jenkins |

---

## 🚀 Key Features

- ✅ Hybrid Framework (POM + Data-Driven + BDD)
- ✅ Cross-browser testing (Chrome, Firefox, Edge)
- ✅ Parallel execution using Selenium Grid
- ✅ Dockerized test infrastructure
- ✅ CI/CD integration with Jenkins
- ✅ Detailed logging with Log4j2
- ✅ Rich HTML reporting with Extent Reports
- ✅ Screenshot capture on failure

---

## 🏗 Architecture Diagram

```mermaid
flowchart LR

A[Tester / Developer] --> B[GitHub Repository]

B --> C[Jenkins Pipeline]

C --> D[Maven Build]
D --> E[TestNG + Cucumber Execution]

E --> F[Selenium WebDriver]

F --> G[Selenium Grid Hub]

G --> H[Docker Containers]
H --> I[Chrome Node]
H --> J[Firefox Node]
H --> K[Edge Node]

E --> L[Logs - Log4j2]
E --> M[Reports - Extent Reports]

M --> N[HTML Reports]
L --> O[Execution Logs]
```

---

## 📂 Project Structure

OpencartV1.0
├── src/test/java
│   ├── pageObjects
│   ├── stepDefinitions
│   ├── testCases
│   ├── testBase
│   └── utilities
├── src/test/resources
│   ├── features
│   ├── config.properties
│   └── log4j2.xml
├── testdata
├── reports
├── screenshots
├── docker-compose.yaml
└── pom.xml

---

## ⚙️ Prerequisites

Ensure the following are installed:

- Java 11
- Maven
- Docker Desktop
- Jenkins (optional for CI/CD)

---

## 🛠 Setup & Installation

```bash
git clone https://github.com/aditya786786/OpencartV1.0.git
cd OpencartV1.0
mvn clean install -DskipTests
```

---

## 🧪 Test Execution

### ▶️ Run Tests Locally
```bash
mvn test -DsuiteXmlFile=master.xml
```

### 📊 Data-Driven Tests
```bash
mvn test -DsuiteXmlFile=grouping.xml
```

---

## 🐳 Run Tests using Docker (Selenium Grid)

```bash
# Start Grid
docker-compose up -d

# Verify Grid
http://localhost:4444

# Execute Tests
mvn test -DsuiteXmlFile=grid-docker.xml

# Stop Grid
docker-compose down
```

---

## 🔄 CI/CD Integration (Jenkins)

- Trigger builds via GitHub commits
- Execute tests using Maven
- Generate Extent Reports automatically
- Archive reports as build artifacts

---

## 📸 Test Reports & Execution

> *(Add your screenshots inside `/screenshots` folder)*

### 🔹 Extent Report
![Extent Report](screenshots/extent-report.png)

### 🔹 Test Execution Summary
![Execution](screenshots/test-execution.png)

### 🔹 Logs Output
![Logs](screenshots/logs.png)

---

## 📊 Reporting & Logs

- 📄 Extent Reports (HTML-based detailed reports)
- 🧾 Log4j2 logs for debugging and traceability
- 📸 Automatic screenshot capture on test failure

---

## 🔮 Future Enhancements

- 🔹 Integration with BrowserStack / LambdaTest
- 🔹 AI-based self-healing locators
- 🔹 API + UI integrated automation
- 🔹 Allure Reporting integration

---

## 👤 Author

**Aditya Tiwari**  
QA Automation Engineer  

🔗 LinkedIn: https://www.linkedin.com/in/aditya-tiwari-601306174/  
💻 GitHub: https://github.com/aditya786786  

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!
