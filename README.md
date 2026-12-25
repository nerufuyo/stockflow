<img src=".github/banner.jpg" alt="StockFlow: 40 orders arrive for 10 units, 10 are created and nothing is oversold" width="100%">

# StockFlow

An inventory and sales app that never sells what isn't on the shelf. There are 8 monitors in the seed data. Try to sell 9:

```
POST /api/orders
{"customer":"Demo","items":[{"sku":"ELC-1004","qty":9}]}

409 Conflict
{"error":{"code":"INSUFFICIENT_STOCK","message":"Insufficient stock: 8 available","sku":"ELC-1004","available":8}}
```

That refusal is the point of the project. One of the tests sends 40 orders at once for 10 units: exactly 10 go through and the stock ends at 0.

Around it is a small inventory and sales module, a Go and PostgreSQL API with a React and TypeScript UI. A supervisor manages products, moves stock in and out, and records orders that take from it. It follows a written brief, with a few extras.

```sh
docker compose up --build
```

Then open http://localhost:3000. The API is on 8080 and Postgres on 5433, with user, password and database all `stockflow`. `FRONTEND_PORT`, `BACKEND_PORT` and `POSTGRES_PORT` change that. Seed data loads on the first start only, and `docker compose down -v` resets it.

**There is no login.** Anyone who can reach the API can change stock.

## Why it can't oversell

- Stock drops in one guarded `UPDATE ... WHERE stock >= qty`, with `CHECK (stock >= 0)` behind it. Nothing reads first, so no second order can slip in between
- An order is one transaction. If one item is short, nothing is saved
- Products are locked in SKU order, so two orders can't block each other
- Cancelling puts the stock back, once, even if you ask twice
- Every change writes a movement, and stock always equals in minus out

Prices work the same way: they come from the database, and whatever price a client sends is ignored.

## Routes

| Route | What it does |
|---|---|
| `GET /api/products` | List. Takes `search`, `status` (`active`, `inactive`, `low_stock`), `page`, `limit` |
| `GET /api/products/summary` | Totals for the summary cards |
| `POST /api/products`, `PUT` and `DELETE /api/products/{id}` | Create, update, delete |
| `POST /api/products/{id}/stock` | Move stock: `{"type":"in","qty":10,"note":"Restock"}` |
| `GET /api/products/{id}/movements` | Stock history |
| `GET /api/orders`, `GET /api/orders/{id}` | List and details |
| `POST /api/orders` | Create, as above |
| `POST /api/orders/{id}/cancel` | Cancel and restore stock |
| `GET /api/reports/daily-sales?date=` | One day in Asia/Jakarta time, without cancelled orders |

House rules:
- Send an `Idempotency-Key` header with an order and a retry returns the first order instead of a second one
- Low stock means 10 or fewer
- Inactive products can't be ordered
- Products with history can't be deleted, and a SKU used in an order can't be renamed

## Working on it

You need Go 1.26 and Node 22. From the root, each in its own terminal:

```sh
docker compose up -d db
cd backend && go run ./cmd/api         # http://localhost:8080
cd frontend && npm ci && npm run dev   # http://localhost:5173
```

Tests:

```sh
docker compose run --rm backend-test   # real handlers, real Postgres, race detector. Needs only Docker
cd frontend && npm ci && npm test
```

Backend tests use their own `stockflow_test` database, so your data is safe.

**Not there yet:** a migration tool, login, paging for movements, browser tests and CI.

Built in one Claude Code (AI) session. The backend uses only the Go standard library and `pgx`, the frontend only React.
