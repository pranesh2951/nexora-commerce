# Telemetry Instrumentation — NEXORA Commerce

NEXORA Commerce includes OpenTelemetry-compatible frontend instrumentation in `src/instrumentation/telemetry.ts`.

## Context Propagation

Every outgoing Axios request via `src/services/apiClient.ts` automatically attaches:
- `traceparent`: W3C Trace Context (`00-<32-hex-traceId>-<16-hex-spanId>-01`)
- `X-Correlation-ID`: Unique UUID per request

## Captured Signals

1. **Page Navigation (`page_navigation`):** Emitted on route changes in `MainLayout.tsx` with `page.path` and `page.title`, incrementing `nexora.web.page_views`.
2. **HTTP Client Spans & Metrics (`api_request`):** Records `http.method`, `http.url`, `http.status_code`, and `http.duration_ms` (`nexora.web.http_request_duration_ms`).
3. **API Errors (`api_error`):** Records network timeouts, 4xx/5xx status codes, and error messages (`nexora.web.api_errors`).
4. **Checkout Failures (`checkout_failure`):** Emitted whenever payment simulation fails or order creation fails (`nexora.web.checkout_failures`).
5. **Cart Operations (`cart_operation`):** Tracks `add`, `remove`, `update_qty`, and `clear` with `product.id`, `cart.quantity`, and `cart.total_items`.
6. **Customer Interactions (`customer_interaction`):** Tracks search submissions, filter changes, wishlist toggles, and delivery location updates.

## OTLP Export

Configure the following environment variables to stream OTLP/HTTP JSON payloads to your OpenTelemetry Collector:

- `VITE_TELEMETRY_ENDPOINT` (traces)
- `VITE_TELEMETRY_METRICS_ENDPOINT` (metrics)
- `VITE_TELEMETRY_LOGS_ENDPOINT` (logs)

Telemetry transport failures are isolated and never interrupt storefront operations, and no privileged monitoring credentials are stored in the frontend.
