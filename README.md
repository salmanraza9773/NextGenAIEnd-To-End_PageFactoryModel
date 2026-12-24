# ParaBank PageFactory Registration Tests

A Java Selenium project for automating ParaBank registration with page classes and Maven.

![Java](https://img.shields.io/badge/Java-11-ED8B00?logo=openjdk&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-WebDriver-43B02A?logo=selenium&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)

## Features

- Organize registration interactions into page classes.
- Validate the end-to-end registration flow and success message.
- Build and run the tests through Maven.

## Tech Stack

Java 11, Selenium WebDriver, TestNG/JUnit dependencies, Maven.

## Project Structure

```text
ParaBankPageFactoryModel/pom.xml       Maven configuration
ParaBankPageFactoryModel/src/test/     Page classes and end-to-end test
ParaBankPageFactoryModel/Drivers/      Existing browser driver
```

## Getting Started

Requires JDK 11+, Maven, Chrome, and a compatible browser driver.

```bash
cd ParaBankPageFactoryModel
mvn test
```

The repository includes generated `target/` and TestNG output; these can be ignored for future builds, but existing tracked files are retained.

## Demo

Add a verified test report or recording here.

## Author and License

[@salmanraza9773](https://github.com/salmanraza9773) · License not specified.
