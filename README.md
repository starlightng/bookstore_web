# Page Turner Books

A Spring Boot and Thymeleaf bookstore catalogue. It includes a home page, featured books, a searchable catalogue, book detail pages, and an about page.

## Requirements

- JDK 17 or later
- Maven 3.6.3 or later
- For an external servlet container: Tomcat 10.1 or another Servlet 5.0+ compatible container

## Build the deployable WAR

From the project root, run:

```bash
mvn clean package
```

The build runs the application tests and creates:

```text
target/bookstore-0.0.1-SNAPSHOT.war
```

The WAR is executable as a standalone Spring Boot app:

```bash
java -jar target/bookstore-0.0.1-SNAPSHOT.war
```

It listens on port `8088` by default. Set `SERVER_PORT` to use another port:

```bash
SERVER_PORT=9090 java -jar target/bookstore-0.0.1-SNAPSHOT.war
```

## Deploy to Tomcat

Use Tomcat 10.1 or another compatible Servlet container. Copy the WAR into the container's `webapps` directory, naming it `bookstore.war`:

```bash
cp target/bookstore-0.0.1-SNAPSHOT.war "$CATALINA_BASE/webapps/bookstore.war"
```

Start or restart Tomcat. The app will be available at:

```text
http://<server>:8080/bookstore/
```

The container controls the listening port in this deployment mode. To serve the application at the root context, deploy it as `ROOT.war` instead.

## Run as a Linux service

The included deployment script installs the executable WAR as a systemd service on port `8088`, then opens that port in an active UFW or firewalld configuration:

```bash
mvn clean package
sudo ./deploy/deploy.sh
```

To select a different port:

```bash
sudo PORT=9090 ./deploy/deploy.sh
```

Check service status and logs with:

```bash
systemctl status bookstore
journalctl -u bookstore -f
```

If the server is in a cloud environment, allow the selected port in its network or security-group rules as well.

## Configuration

- `SERVER_PORT` changes the port when running the executable WAR.
- `spring.thymeleaf.cache` is enabled by default for deployment.

## Current application scope

The catalogue is sample data held in memory by `BookService`. It resets when the application restarts. The project does not yet include a database, customer accounts, inventory management, shopping cart, order processing, or payment integration.
