# API Integration Guide — NEXORA Commerce

## Microservice Domains

All endpoints are configured via `VITE_*` environment variables in `.env.local` (see `.env.example`):

| Domain | Env Variable | Default Path |
| :--- | :--- | :--- |
| Identity | `VITE_IDENTITY_API_URL` | `http://localhost:8081/api/v1/identity` |
| Product | `VITE_PRODUCT_API_URL` | `http://localhost:8082/api/v1/products` |
| Inventory | `VITE_INVENTORY_API_URL` | `http://localhost:8083/api/v1/inventory` |
| Cart | `VITE_CART_API_URL` | `http://localhost:8084/api/v1/cart` |
| Order | `VITE_ORDER_API_URL` | `http://localhost:8085/api/v1/orders` |
| Payment | `VITE_PAYMENT_API_URL` | `http://localhost:8086/api/v1/payments` |
| Shipping | `VITE_SHIPPING_API_URL` | `http://localhost:8087/api/v1/shipping` |
| Support | `VITE_SUPPORT_API_URL` | `http://localhost:8088/api/v1/support` |

## Explicit Demo Adapter Policy

- NEXORA **never** silently substitutes fake data when a live backend request fails.
- When `VITE_ENABLE_DEMO_ADAPTER=false` (recommended for Project Sentinel live runs), any unreachable service raises an `ApiServiceError` and renders `BackendErrorBanner` with the exact endpoint and error message.
- `identityService` (Login / Register) **always** calls the live Identity microservice and displays a clear connection error if unavailable.
- For offline UI preview without running backend services, set `VITE_ENABLE_DEMO_ADAPTER=true` or toggle **Demo Adapter: ON** in the secondary navigation bar.

## Simulated Payment Contracts

- **Test Card `4242`:** Deterministic approval (`SUCCEEDED`).
- **Test Card `0002`:** Deterministic decline (`FAILED`) — triggers `checkout_failure` telemetry and prevents order creation.
- **Test UPI `fail@simupi`:** Deterministic rejection (`FAILED`).
- **Cash on Delivery:** `PENDING_COD` — creates order in `PROCESSING` status.
