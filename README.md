# testapp

A Mule 4 integration application that exposes a simple welcome endpoint and an order-management HTTP API. The application is built with Maven and runs on Mule Runtime 4.12.0 with Java 17.

## Features

- HTTP listener on port `8081`
- Welcome endpoint at `/test/api`
- Order CRUD API at `/api/orders`
- In-memory Mule ObjectStore persistence
- DataWeave JSON transformations
- Global handling for validation, not-found, and generic server errors
- Rolling-file and test logging configuration

## Technology stack

- Mule Runtime 4.12.0
- Java 17
- Maven
- Mule HTTP Connector 1.12.2
- Mule ObjectStore Connector 1.3.4
- Mule Sockets Connector 1.2.10
- DataWeave 2.0

## Repository structure

```text
src/main/mule/
  testapp.xml              HTTP listener and welcome flow
  order-management.xml     Order CRUD flows and global error handler
src/main/resources/
  application-types.xml    Mule application type catalog
  log4j2.xml               Runtime rolling-file logging configuration
src/test/resources/
  log4j2-test.xml          Test logging configuration
exchange-docs/
  home.md                  Placeholder for Anypoint Exchange documentation
pom.xml                    Maven build and Mule dependencies
mule-artifact.json         Mule runtime and Java version metadata
```

## Requirements

- JDK 17
- Apache Maven
- Mule Runtime 4.12.0 or an environment that supports Mule Maven Plugin 4.10.4
- Access to the configured Maven repositories when dependencies are resolved

## Build

```bash
mvn clean package
```

The Maven build produces a Mule deployable application in `target/`.

## Run

Deploy and start the application with the Mule runtime available in your development environment:

```bash
mvn mule:deploy
```

The HTTP listener binds to `0.0.0.0:8081`.

Anypoint Studio users can also import this project as a Mule project and run `testapp.xml` or the application directly from the IDE.

No environment variables or external secrets are configured in the current implementation.

## API endpoints

### Welcome endpoint

```http
GET /test/api
```

Response:

```json
{
  "message": "Welcome hello World..!"
}
```

Example:

```bash
curl http://localhost:8081/test/api
```

### Create an order

```http
POST /api/orders
Content-Type: application/json
```

Request body:

```json
{
  "customerId": "C1",
  "items": [
    {
      "sku": "ITEM-1",
      "quantity": 1
    }
  ],
  "totalAmount": 100,
  "status": "PENDING"
}
```

Example:

```bash
curl -X POST http://localhost:8081/api/orders \
  -H "Content-Type: application/json" \
  -d '{"customerId":"C1","items":[{"sku":"ITEM-1","quantity":1}],"totalAmount":100}'
```

The API generates an order ID and timestamps and stores the order in Mule ObjectStore.

### Get all orders

```http
GET /api/orders
```

Example:

```bash
curl http://localhost:8081/api/orders
```

The response contains an `orders` array and a `total` count.

### Get an order

```http
GET /api/orders/{orderId}
```

Example:

```bash
curl http://localhost:8081/api/orders/<orderId>
```

### Delete an order

```http
DELETE /api/orders/{orderId}
```

Example:

```bash
curl -X DELETE http://localhost:8081/api/orders/<orderId>
```

## Error responses

| Status | Scenario |
|---|---|
| `400` | `customerId`, `items`, or `totalAmount` is missing |
| `404` | The requested order does not exist |
| `500` | An unexpected application error occurs |

The shared `globalErrorHandler` in `src/main/mule/order-management.xml` formats errors as JSON.

## Persistence notes

Orders are stored in the `OrderStore` Mule ObjectStore. This configuration does not specify an external database or persistent store, so data availability and retention follow the Mule runtime/ObjectStore deployment environment.

## Logging

- Runtime logs are configured in `src/main/resources/log4j2.xml` and roll at 10 MB, retaining up to 10 files.
- Test logs are configured in `src/test/resources/log4j2-test.xml`.
- Runtime output is written to the Mule runtime log under the application log name `testapp.log`.
