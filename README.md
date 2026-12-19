# First Spring Boot Application

## About the Project

A small Spring Boot MVC application that demonstrates HTTP GET requests, controller responses, Thymeleaf templates and request parameters. The greeting page displays a name supplied in the URL or a default name.

## Technologies Used

- Java 21
- Spring Boot 4.2.0 (declared in `pom.xml`)
- Spring Web MVC
- Thymeleaf
- Maven and Maven Wrapper
- HTML and CSS

## Features

- Return a plain-text response from the home endpoint.
- Render a greeting using a Thymeleaf template.
- Accept an optional `name` query parameter.
- Display the Vistula image from static resources.

## Project Structure

```text
src/main/
├── java/pl/edu/vistula/FirstProjectJaaSpring/
│   ├── FirstProjectJaaSpringApplication.java
│   └── controller/HelloController.java
└── resources/
    ├── application.properties
    ├── static/images/vistula.png
    └── templates/greeting.html
src/test/
pom.xml
mvnw
mvnw.cmd
```

## Endpoints

| Method | Path | Result |
| --- | --- | --- |
| GET | `/` | Plain-text welcome message |
| GET | `/greeting` | Greeting using the default name `World` |
| GET | `/greeting?name=Elbek` | Personalized greeting |

## How to Run

Install JDK 21 and make sure `JAVA_HOME` points to it. Maven Wrapper downloads the required Maven distribution and dependencies on the first run.

From the repository root, run in PowerShell.

```powershell
.\mvnw.cmd spring-boot:run
```

On Linux or macOS, run `./mvnw spring-boot:run`. Alternatively, open `pom.xml` in IntelliJ IDEA, select JDK 21 and run `FirstProjectJaaSpringApplication`.

Open [http://localhost:8080/](http://localhost:8080/) in your browser. Press Ctrl+C in the terminal to stop the application.

Run the tests with `.\mvnw.cmd test` on Windows.

## Screenshots and Use Cases

### Home page

The home endpoint returns a plain-text message.

![Home page](src/main/resources/screenshots/hello.png)

### Default greeting

Without a name parameter, the page displays the default greeting and the Vistula image.

![Default greeting](src/main/resources/screenshots/greeting-default.png)

### Personalized greeting

The name parameter changes the greeting rendered by Thymeleaf.

![Personalized greeting](src/main/resources/screenshots/greeting.png)

## Learning Outcomes

- Use `@Controller`, `@GetMapping` and `@ResponseBody`.
- Read optional parameters with `@RequestParam`.
- Pass data to a Thymeleaf view through the Spring MVC model.
- Serve static images and test endpoints in a browser.
