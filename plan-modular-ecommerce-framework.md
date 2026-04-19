# Plan: Modular Ecommerce Framework (DeeCommerce)

## Overview

Build a WooCommerce-like modular ecommerce system using Next.js 14+ (App Router), Payload CMS for backend/admin, and a plugin architecture. The system will have a customer-facing storefront, admin panel, and extensible plugin system distributed via NPM packages.

**Recommended Tech Stack:**

- **Frontend:** Next.js 14+ (App Router, React Server Components)
- **Backend/CMS:** Payload CMS 2.x (provides admin UI, REST/GraphQL APIs, type-safe collections)
- **Database:** PostgreSQL (better for complex queries, relationships, transactions)
- **Auth:** Payload's built-in auth + JWT (handles both admin and customer auth)
- **Styling:** Tailwind CSS + shadcn/ui components
- **State Management:** React Server Components + Zustand (client state only)
- **Payments:** Stripe SDK (core) + plugin architecture for others
- **Email:** Resend or SendGrid
- **ORM:** Payload's built-in (wraps MongoDB/Postgres drivers)

**Architecture Pattern:** Monorepo with plugin system

---

## Implementation Steps

### Phase 1: Foundation & Core Setup (Steps 1-4)

**Step 1: Initialize Monorepo Structure**
Create workspace with the following structure:

```
DeeCommerce/
├── apps/
│   ├── storefront/          # Next.js customer-facing app
│   └── admin/               # Payload CMS admin (can be embedded in Next.js)
├── packages/
│   ├── core/                # Core ecommerce logic
│   ├── database/            # Payload collections & schemas
│   ├── types/               # Shared TypeScript types
│   ├── ui/                  # Shared UI components
│   └── plugin-system/       # Plugin SDK and registry
├── plugins/
│   ├── stripe-payment/      # Example payment plugin
│   ├── flat-rate-shipping/  # Example shipping plugin
│   └── email-notifications/ # Example notification plugin
└── package.json             # Root workspace config (pnpm/npm workspaces)
```

Tools: pnpm workspaces (or npm/yarn workspaces), Turborepo (optional for build optimization)

**Step 2: Setup Payload CMS with PostgreSQL**

- Install Payload CMS in the monorepo
- Configure PostgreSQL connection
- Create initial collections: Products, Orders, Customers, Categories, Tags
- Setup Payload's built-in admin UI (accessible at /admin)
- Configure authentication for admin users and customer users (using Payload's auth)

**Step 3: Define Core Data Models** (_depends on Step 2_)
Create Payload collections in `packages/database/collections/`:

- **Products Collection:**
  - Fields: title, slug, description, price, salePrice, sku, type (simple/variable/grouped/external), images, categories, tags, inventory, status
  - Hooks: Auto-generate slug, sync to search index
  - Support for product variations (use nested array field)
- **Orders Collection:**
  - Fields: orderNumber, customer (relationship), items, subtotal, tax, shipping, total, status, paymentMethod, shippingAddress, billingAddress, notes
  - Hooks: Status change notifications, inventory updates
- **Customers Collection:**
  - Use Payload's auth collection
  - Additional fields: addresses, orderHistory (virtual), preferences
- **Categories & Tags Collections:**
  - Hierarchical structure for categories
  - Slug generation hooks

**Step 4: Build Plugin System Architecture** (_parallel with Step 3_)
Create `packages/plugin-system/` with:

- **PluginRegistry:**
  - Central registry for discovering and loading plugins
  - Plugin lifecycle hooks: init, beforeProductCreate, afterOrderCreate, etc.
  - Plugin manifest validation (name, version, dependencies, hooks)
- **Plugin SDK:**
  - Base Plugin class with standardized API
  - Hook registration system (registerHook, executeHook)
  - Configuration management (each plugin gets its own config in database)
- **Plugin Types:**
  - Payment Gateway Plugin (processPayment, refund, webhook handlers)
  - Shipping Method Plugin (calculateRate, validateAddress)
  - Tax Calculator Plugin (calculateTax)
  - Notification Plugin (sendEmail, sendSMS)
  - Analytics Plugin (trackEvent, trackConversion)

Design: Plugins are NPM packages with a standard interface. They export a default class extending BasePlugin.

---

### Phase 2: Core Ecommerce Features (Steps 5-8)

**Step 5: Build Storefront Foundation** (_depends on Step 2_)
In `apps/storefront/`:

- Setup Next.js 14 with App Router
- Create dynamic routes for products: `/products/[slug]` - queries Payload API
- Product listing pages with server-side rendering
- Category/tag archive pages: `/category/[slug]`
- Search functionality with filters
- Shopping cart (client-side state with Zustand, persisted to localStorage)

Auto-route generation: Use Payload's `afterChange` hook on Products collection to revalidate Next.js route cache when products are added/updated.

**Step 6: Implement Product Type System** (_depends on Step 5_)

- **Simple Products:** Single price, direct add to cart
- **Variable Products:** Attributes (size, color) with variations (combinations of attributes)
- **Grouped Products:** Multiple products sold together (bundle)
- **External Products:** Link to external URL, "Buy Now" button

Create reusable components for each product type in `packages/ui/`.

**Step 7: Build Order Management System** (_depends on Step 5, 6_)

- Cart to order conversion flow
- Checkout page with:
  - Customer details form (guest or logged-in)
  - Shipping address & method selection (plugin-based)
  - Payment method selection (plugin-based)
  - Order review and confirmation
- Order processing:
  - Inventory deduction
  - Order status workflow (pending → processing → completed → shipped)
  - Payment processing via plugin system
- Customer order history page

**Step 8: Admin Panel Features** (_depends on Step 2_)
Payload CMS provides the admin UI, but customize:

- Dashboard with sales overview, recent orders, low stock alerts
- Product management:
  - Bulk operations (edit, delete, export)
  - Import products via CSV
  - Media library for product images
- Order management:
  - Order detail view with edit capabilities
  - Status update actions
  - Refund processing (via payment plugin)
  - Print invoice/packing slip
- Customer management:
  - Customer list with filters
  - Order history per customer
  - Customer groups/segments

Extend Payload's admin with custom React components for specialized views.

---

### Phase 3: Store Features & Integrations (Steps 9-12)

**Step 9: Shipping System** (_depends on Step 7_)

- Create shipping calculator plugin interface in `packages/plugin-system/`
- Build base shipping plugin: `plugins/flat-rate-shipping/`
  - Fixed rate per order
  - Rate based on weight/quantity
  - Free shipping threshold
- Shipping zones configuration in admin
- Integrate with checkout flow

**Step 10: Tax Calculation** (_depends on Step 7_)

- Create tax calculator plugin interface
- Build basic tax plugin:
  - Tax rates by region
  - Tax class assignment to products (standard, reduced, zero-rated)
  - Configurable: tax included in price or added at checkout
- Display tax breakdown in order summary

**Step 11: Payment Gateway Integration** (_depends on Step 7_)

- Create payment gateway plugin interface
- Build Stripe plugin: `plugins/stripe-payment/`
  - Stripe Checkout integration
  - Webhook handling for payment confirmation
  - Refund support
  - Test mode configuration
- Payment method selection in checkout
- Support for multiple payment methods (via additional plugins)

**Step 12: Email Notification System** (_depends on Step 7_)

- Build email notification plugin: `plugins/email-notifications/`
- Email templates (React Email or MJML):
  - Order confirmation
  - Order status updates
  - Shipping confirmation with tracking
  - Password reset, account creation
- Queue system for reliable delivery (optional: Bull/BullMQ with Redis)
- Admin settings for customizing email content

---

### Phase 4: Plugin Ecosystem & Advanced Features (Steps 13-15)

**Step 13: Plugin Discovery & Installation** (_depends on Step 4_)

- Plugin configuration collection in Payload (stores installed plugins and their configs)
- Admin UI for plugin management:
  - List installed plugins
  - Enable/disable plugins
  - Configure plugin settings (custom React forms)
- Plugin installation process:
  - Install NPM package: `npm install @deecommerce-plugins/paypal`
  - Register in config: Add to Payload config's plugins array
  - Auto-detect and register hooks

**Step 14: Build Example Plugins** (_depends on Step 13_)
Create 2-3 essential plugins to demonstrate the system:

1. **PayPal Payment Gateway**
   - PayPal SDK integration
   - Same interface as Stripe plugin
2. **Table Rate Shipping**
   - Complex shipping rates based on multiple conditions
   - Weight, destination, item quantity matrices
3. **Google Analytics Plugin**
   - Track ecommerce events
   - Product views, add to cart, purchase completion
   - Admin dashboard with analytics summary

Each plugin is a separate NPM package: `@deecommerce-plugins/plugin-name`

**Step 15: Advanced Admin Features** (_depends on Step 8, 13_)

- Reports & Analytics:
  - Sales reports (daily, monthly, yearly)
  - Product performance
  - Customer insights
- Coupon & Discount system:
  - Percentage/fixed discounts
  - Product/category restrictions
  - Usage limits and expiration
- Inventory management:
  - Stock tracking
  - Low stock alerts
  - Backorder support
- Settings panel:
  - Store configuration (name, logo, currency)
  - Email settings
  - Tax/shipping zones

---

## Relevant Files & Conventions

### To Create:

- Root: `package.json` (pnpm workspace config), `turbo.json` (optional)
- `apps/storefront/app/` - Next.js App Router pages
- `apps/storefront/app/products/[slug]/page.tsx` - Dynamic product page
- `packages/core/src/cart/CartManager.ts` - Cart logic
- `packages/core/src/orders/OrderProcessor.ts` - Order processing
- `packages/database/collections/Products.ts` - Payload Products collection
- `packages/database/collections/Orders.ts` - Payload Orders collection
- `packages/plugin-system/src/PluginRegistry.ts` - Plugin loader and registry
- `packages/plugin-system/src/BasePlugin.ts` - Base plugin class
- `packages/types/src/Product.ts` - Shared TypeScript types
- `plugins/stripe-payment/src/index.ts` - Stripe plugin entry point

### Naming Conventions:

- Collections: PascalCase singular (Product, Order, Customer)
- Files: PascalCase for classes/components, kebab-case for utilities
- Plugins: `@deecommerce-plugins/` scope on NPM
- API routes: `/api/v1/[resource]`

---

## Verification Steps

### After Phase 1:

1. Verify Payload admin accessible at `http://localhost:3000/admin`
2. Create a test product in admin, verify it saves to PostgreSQL
3. Test plugin registry loads a mock plugin successfully
4. Run TypeScript compilation across all packages: `pnpm build`

### After Phase 2:

1. Navigate to `/products/[slug]` and verify product renders from Payload API
2. Add product to cart and verify cart state persists in localStorage
3. Complete a test order as a guest customer
4. Verify order appears in admin panel with correct status
5. Test each product type (simple, variable, grouped, external)

### After Phase 3:

1. Test checkout flow end-to-end with Stripe test cards
2. Verify shipping cost calculation displays correctly
3. Verify tax calculation for different regions
4. Check order confirmation email is sent
5. Test order status change triggers email notification

### After Phase 4:

1. Install a plugin via NPM and verify it registers in admin
2. Enable/disable plugins from admin panel
3. Verify plugin hooks execute (add console logs)
4. Test multiple payment gateways work side-by-side
5. Run full regression: create product → place order → process payment → ship order

### Performance Testing:

1. Load test storefront with 1000+ products
2. Measure time to interactive (TTI) for product pages
3. Test admin panel with 10,000+ orders
4. Verify plugin overhead is minimal (< 50ms per hook execution)

---

## Decisions & Rationale

### 1. Payload CMS vs. Custom Backend

**Decision:** Use Payload CMS
**Rationale:**

- Provides admin UI out of the box (saves weeks of development)
- Type-safe collections with auto-generated TypeScript types
- Built-in REST & GraphQL APIs
- Built-in auth system for both admins and customers
- Active development and community
- Adds one major dependency but eliminates 5+ others (admin UI framework, auth, CRM, API layer)

**Trade-off:** Learning curve for Payload, but documentation is excellent

### 2. PostgreSQL vs. MongoDB

**Decision:** PostgreSQL
**Rationale:**

- Ecommerce requires complex queries (JOIN orders with customers, product variants)
- Better transaction support for order processing
- More mature ecosystem for reporting/analytics
- Payload supports both equally well

**Trade-off:** Slightly less flexible schema changes, but migrations handle this

### 3. Monorepo vs. Multi-repo

**Decision:** Monorepo with workspaces
**Rationale:**

- Shared types and utilities across storefront/admin/plugins
- Easier local development (single install, shared deps)
- Atomic commits across core + plugins
- Better DX with TypeScript project references

**Trade-off:** Initial setup complexity, but Turborepo simplifies this

### 4. Plugin Distribution via NPM

**Decision:** NPM packages with standard naming (@deecommerce-plugins/\*)
**Rationale:**

- Familiar workflow for developers
- Version management via semver
- Dependency resolution handled by NPM
- Security scanning via npm audit
- Can create private registry for paid plugins later

**Trade-off:** Requires build step and publish workflow, but aligns with Node.js ecosystem

### 5. Auto-route Generation

**Decision:** Use Payload hooks + Next.js revalidation
**Rationale:**

- When product is created/updated in admin, Payload's `afterChange` hook triggers Next.js `revalidatePath()` or `revalidateTag()`
- Keeps frontend in sync with backend automatically
- No need for separate sync job

**Implementation:** Payload config will call Next.js API route for revalidation

### 6. Authentication Strategy

**Decision:** Payload's built-in auth with JWT
**Rationale:**

- Single auth system for both admins and customers (different collections)
- Role-based access control (RBAC) built-in
- Session management handled by Payload
- Fewer dependencies than NextAuth.js or Clerk

**Trade-off:** Not as feature-rich as Auth0/Clerk, but sufficient for ecommerce

---

## Scope Boundaries

### Included in Core:

- Product management (4 types: simple, variable, grouped, external)
- Order management (full lifecycle)
- Customer accounts
- Basic admin dashboard
- Cart and checkout
- Plugin system architecture
- 2-3 example plugins (payment, shipping, email)
- Categories and tags
- Basic tax and shipping calculation

### Excluded (Future Enhancements or Plugins):

- Multi-vendor/marketplace features
- Subscription products
- Advanced inventory management (warehouses, transfers)
- Advanced SEO features (though Next.js has good defaults)
- Mobile app
- Multi-language/multi-currency (i18n)
- Advanced marketing automation
- Abandoned cart recovery
- Product reviews and ratings (could be Phase 5)
- Affiliate system
- Gift cards and store credit
- Point-of-sale (POS) system

### Plugin-first Features:

These should be plugins, not in core:

- Advanced shipping integrations (UPS, FedEx, DHL APIs)
- Payment gateways beyond Stripe (PayPal, Square, Authorize.net)
- Third-party analytics (Google Analytics, Mixpanel)
- Email marketing (Mailchimp, Klaviyo)
- Accounting integration (QuickBooks, Xero)

---

## Architecture Challenges & Mitigations

### Challenge 1: Plugin System Complexity

**Risk:** Hooks can create unpredictable behavior if plugins interfere with each other
**Mitigation:**

- Well-defined hook execution order (priority system)
- Isolated plugin contexts (plugins can't directly access each other)
- Comprehensive plugin SDK documentation with examples
- Validation layer for plugin manifests
- Sandbox environment for testing plugins

### Challenge 2: Performance with Many Plugins

**Risk:** Multiple plugins hooking into same event could slow down requests
**Mitigation:**

- Async hook execution where possible
- Limit synchronous hooks to critical paths only
- Cache plugin configurations
- Lazy-load plugins (only load when feature is used)
- Performance monitoring per plugin

### Challenge 3: Database Schema Evolution

**Risk:** Product variations and order structures can become complex
**Mitigation:**

- Use Payload's flexible field types (array, group, blocks)
- Database migrations for schema changes
- Version API endpoints to avoid breaking changes
- Keep product variants as separate collection (not nested array) for complex queries

### Challenge 4: Next.js + Payload Integration

**Risk:** Running Payload CMS alongside Next.js can be tricky (two servers or embedded?)
**Mitigation:**

- **Option A (Recommended):** Embed Payload in Next.js as API routes (`app/api/[...payload]/route.ts`)
- **Option B:** Run as separate server (Payload on :3001, Next.js on :3000)
- Use Next.js API routes to proxy Payload's REST API
- Reference: Payload's official Next.js integration guide

### Challenge 5: Real-time Inventory Sync

**Risk:** Race conditions when multiple orders purchase last item in stock
**Mitigation:**

- Use PostgreSQL row-level locking during checkout
- Implement optimistic locking (version field on products)
- Queue system for high-traffic products
- Reserve inventory during checkout, release if payment fails

### Challenge 6: Type Safety Across Boundaries

**Risk:** TypeScript types can diverge between Payload collections, API, and frontend
**Mitigation:**

- Generate TypeScript types from Payload collections (built-in feature)
- Share types package across workspace
- Use tRPC or GraphQL with codegen for type-safe API calls
- Strict TypeScript config (`strict: true`)

### Challenge 7: Testing Plugin Ecosystem

**Risk:** Hard to test all plugin combinations
**Mitigation:**

- Unit tests for each plugin in isolation
- Integration tests for core + single plugin
- Contract testing: verify plugins implement required interface
- Provide test harness/mock environment for plugin developers
- Automated compatibility checks (matrix testing)

---

## Recommended Development Order

1. **Week 1-2:** Phase 1 (Foundation) - Get Payload running, basic collections, plugin architecture design
2. **Week 3-4:** Phase 2 (Core) - Storefront pages, product displays, basic cart/checkout
3. **Week 5-6:** Phase 3 (Integrations) - Payment, shipping, tax, email
4. **Week 7-8:** Phase 4 (Plugins) - Build example plugins, plugin management UI
5. **Week 9+:** Testing, refinement, documentation, deploy

**MVP Milestone (End of Week 6):** Functional store where customers can browse products, add to cart, checkout, and pay. Admins can manage products and view orders.

---

## Further Considerations

### 1. Should we use Turborepo for build optimization?

**Recommendation:** Yes for large monorepos (5+ packages), optional for smaller setups

- **Pros:** Faster builds with caching, parallel task execution, better DX
- **Cons:** Additional configuration, learning curve
- **Alternative:** Plain pnpm workspaces with npm scripts

### 2. How should product images be stored?

**Options:**

- **Option A:** Payload's built-in media upload (stores in database or local filesystem)
- **Option B:** Cloud storage (Cloudinary, AWS S3) with Payload adapter
- **Recommendation:** Start with Payload's built-in for simplicity, add cloud storage plugin later for better CDN performance

### 3. Should we implement a GraphQL API?

**Recommendation:** Not initially - REST is simpler and Payload provides both

- Payload auto-generates GraphQL schema from collections
- Can enable GraphQL later if complex querying is needed
- REST is more cache-friendly for Next.js server components

### 4. How to handle plugin versioning and breaking changes?

**Strategy:**

- Plugins declare minimum core version in manifest
- Core version uses semver strictly
- Breaking changes in core = major version bump
- Plugin registry can check compatibility before loading
- Deprecation warnings for 1-2 major versions before removal
