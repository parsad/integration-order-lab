# Integration Order Lab

A Mule 4 project that demonstrates order submission, inventory checks, and idempotent request handling. It uses RAML and APIkit to expose the Orders API, Object Store to retain processed order responses, and MUnit to test the order-processing flow.

## Order submission

Send a `POST` request to `/api/orders`.

| Request | Behaviour |
| --- | --- |
| New order ID | Checks inventory and returns the order decision. |
| Same order ID and same order details | Returns the stored response and skips the inventory check. |
| Same order ID with a different quantity | Returns HTTP `409 Conflict` with `ORDER_ID_CONFLICT`. |

## Architecture

`integration-order-lab` is a single Mule application. APIkit routes order submissions to the `submit-order` flow. The inventory endpoint runs inside the same application and is called over HTTP.

```mermaid
flowchart TD
    Client["POST /api/orders"] --> Router["APIkit Router"]
    Router --> Submit["submit-order"]
    Submit --> Lookup["Look up orderId in Object Store"]
    Lookup -->|New order| Inventory["GET /inventory"]
    Inventory --> Decision["Decide order outcome"]
    Decision --> Save["Store and return response"]
    Lookup -->|Same order details| Replay["Return stored response"]
    Lookup -->|Different quantity| Conflict["Return 409 Conflict"]
```

| Source file | Responsibility |
| --- | --- |
| `src/main/mule/order-api.xml` | Receives API requests and routes order submissions to `submit-order`. |
| `src/main/mule/integration-order-lab.xml` | Checks for duplicate orders, calls inventory for new orders, and stores the order outcome. |
| `src/main/mule/inventory-api.xml` | Exposes `GET /inventory` for stock lookup. |

## Run locally

You need VS Code with Anypoint Code Builder and a JDK compatible with the Mule runtime selected for the project. Maven is required to run the tests from the command line.

1. Open the `integration-order-lab` folder in VS Code.
2. Run the Mule application from Anypoint Code Builder.
3. Keep ports `8081` and `8082` available. The Orders API uses port `8081`, and the same application starts the inventory listener on port `8082`.
4. In Postman, set `baseUrl` to `http://localhost:8081/api` and send a `POST` request to `{{baseUrl}}/orders` with a JSON body.

## Try the API

Run these examples in order in the same terminal. The first command creates a fresh order ID for the demo. All three requests use that ID.

### 1. Submit a new order

```bash
ORDER_ID="ORD-$(uuidgen)"

curl -i -X POST http://localhost:8081/api/orders \
  -H 'Content-Type: application/json' \
  --data "{\"orderId\":\"${ORDER_ID}\",\"itemCode\":\"W-100\",\"quantity\":2}"
```

Expected result: HTTP `200`. The flow checks inventory and returns the order decision. With sufficient stock, the response status is `CONFIRMED`.

### 2. Replay the same request

```bash
curl -i -X POST http://localhost:8081/api/orders \
  -H 'Content-Type: application/json' \
  --data "{\"orderId\":\"${ORDER_ID}\",\"itemCode\":\"W-100\",\"quantity\":2}"
```

Expected result: HTTP `200` with the stored response from step 1. The flow skips the inventory request.

### 3. Change the quantity and reuse the order ID

```bash
curl -i -X POST http://localhost:8081/api/orders \
  -H 'Content-Type: application/json' \
  --data "{\"orderId\":\"${ORDER_ID}\",\"itemCode\":\"W-100\",\"quantity\":3}"
```

Expected result: HTTP `409 Conflict` with the error code `ORDER_ID_CONFLICT`. The flow skips the inventory request.

## Tests and CI

The MUnit suite is in [`src/test/munit/submit-order-test-suite.xml`](src/test/munit/submit-order-test-suite.xml). It covers order confirmation with sufficient stock, inventory connectivity errors, replay of identical orders, and conflicts when the same order ID is reused with a different quantity.

Run the suite from Anypoint Code Builder or run the following command from the directory containing `pom.xml`:

```bash
mvn clean verify
```

GitHub Actions setup is pending. The planned workflow will build the application and run the MUnit suite on pushes and pull requests.