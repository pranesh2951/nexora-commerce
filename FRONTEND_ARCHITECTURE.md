# Frontend Architecture — NEXORA Commerce

## Directory Structure

```text
src/
  app/
    App.tsx               # Root Router, QueryClientProvider, ErrorBoundary, Sonner Toaster
    MainLayout.tsx        # Sticky Header, Outlet, Footer, page navigation telemetry
  components/
    common/               # ErrorBoundary, ProductImage, RatingStars, BackendErrorBanner
    navigation/           # Header, LocationModal, Footer
    product/              # ProductCard (grid & list), ProductSkeleton
  data/
    catalog.ts            # Deterministic synthetic catalog & 10 categories (Demo Adapter only)
    reviews.ts            # Synthetic product reviews (Demo Adapter only)
  instrumentation/
    telemetry.ts          # OpenTelemetry-compatible spans, logs, metrics & W3C traceparent
  pages/
    HomePage.tsx          # Hero banner, 10 category tiles, 7 curated product sections
    ProductCatalogPage.tsx# Multi-faceted filters, sorting, grid/list toggle, pagination
    ProductDetailPage.tsx # Gallery, specs, live inventory, buy box, reviews, related items
    CartPage.tsx          # Quantity controls, subtotal/discount/delivery/tax calculation
    CheckoutPage.tsx      # 5-step checkout + deterministic simulated payment
    LoginPage.tsx         # Live Identity Service authentication
    RegisterPage.tsx      # Live Identity Service registration
    AccountPage.tsx       # Profile, orders, addresses, wishlist, recently viewed
    OrdersPage.tsx        # Order history & status summary
    OrderDetailPage.tsx   # 8-stage order tracking timeline with timestamps
    SupportPage.tsx       # Help Centre, FAQs, ticket submission
  services/
    apiClient.ts          # Axios factory with correlation IDs, traceparent, timing & error mapping
    demoAdapter.ts        # Explicitly-enabled offline adapter (never silent fallback)
    productService.ts     # Product catalog & reviews
    inventoryService.ts   # Stock checks & reservations
    cartService.ts        # Remote cart sync
    orderService.ts       # Order creation & tracking
    paymentService.ts     # Simulated payment gateway
    shippingService.ts    # Delivery quotes & tracking events
    identityService.ts    # Authentication & user profile (always live backend)
    supportService.ts     # Customer support tickets
  stores/
    cartStore.ts          # Persisted cart items & deterministic totals
    authStore.ts          # Persisted AuthSession
    uiStore.ts            # Delivery location, wishlist, recently viewed, Demo Adapter flag
  styles/
    index.css             # Tailwind v4 @theme design tokens & skeleton animations
  types/
    index.ts              # Strict TypeScript domain & API contracts
  utils/
    env.ts                # Typed environment variable accessors
    formatters.ts         # Currency, number, date, and delivery date formatters
```

## State Separation

- **Server State (`TanStack Query`):** Product catalog, product details, inventory checks, reviews, and order history.
- **Client State (`Zustand`):** Shopping cart (`nexora-cart-storage`), auth session (`nexora-auth-storage`), and delivery location / wishlist / recently viewed (`nexora-ui-storage`).
- **Business Logic Isolation:** Presentation components remain declarative; pricing calculations, stock validation, and API calls live in `cartStore.ts` and `src/services/`.
