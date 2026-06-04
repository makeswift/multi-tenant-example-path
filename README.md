# Multi-Tenant Makeswift Implementation (Path-Based / Hybrid)

This project demonstrates multi-tenancy in a Next.js application using Makeswift, where the **URL path** identifies the tenant for public visitors (e.g. `localhost:3000/siteA`), while the **subdomain** identifies the tenant for the Makeswift Visual Builder (e.g. `siteA.localhost:3000`).

## 🏗️ Architecture Overview

This example uses a **hybrid** of path-based and subdomain-based routing:

- **Public viewing** can use either the path (`localhost:3000/siteA/products`) or the subdomain (`siteA.localhost:3000/products`) — both render the same tenant content.
- **The Makeswift Visual Builder requires a subdomain URL.** A Makeswift site's host URL is an origin only and **cannot contain a path**, so `localhost:3000/siteA` cannot be used as a host URL. Each site is configured with a subdomain host URL (`siteA.localhost:3000`) instead.

The tenant is resolved from the subdomain first (so the builder works), and falls back to the first path segment for public path-based URLs.

### How It Works

1. **Resolving the tenant** from the subdomain (relative to `ROOT_DOMAIN`) when present, otherwise from the first URL path segment
2. **Mapping the tenant identifier** to the appropriate Makeswift site API key
3. **Rewriting URLs** so the resolved tenant is always the first path segment
4. **Serving tenant-specific content** from the correct Makeswift site

## 📁 Key Files

### 1. `env.ts` — Environment Configuration

Defines and validates the environment variables: the root domain, the default site API key, and each tenant's subdomain identifier + Makeswift API key.

**Required Environment Variables:**

```bash
ROOT_DOMAIN=localhost         # Root domain the app is served from ("localhost" in dev, e.g. "example.com" in prod)
DEFAULT_MAKESWIFT_SITE_API_KEY=your-default-api-key  # Used for the bare root domain / unscoped paths
SITE_A_SUBDOMAIN=siteA        # Doubles as the subdomain (builder) and the path prefix (public)
SITE_A_MAKESWIFT_SITE_API_KEY=your-api-key-for-site-a
SITE_B_SUBDOMAIN=siteB
SITE_B_MAKESWIFT_SITE_API_KEY=your-api-key-for-site-b
```

### 2. `lib/makeswift/tenants.ts` — Identifier-to-API-Key Mapping

The core multi-tenancy logic, mapping tenant identifiers to Makeswift API keys. `getSubdomainFromHost` extracts the subdomain relative to `ROOT_DOMAIN`; `getTenantFromHost` resolves a host to a known tenant (used by the API handler so the builder connects to the right site).

**The 'default' tenant** is used for the bare root domain, an unscoped path, or any unrecognized host.

### 3. `middleware.ts` — Request Interception & URL Rewriting

The middleware resolves the tenant and rewrites URLs so the tenant is always the first path segment:

1. **Subdomain first:** if the host has a valid tenant subdomain (e.g. `siteA.localhost:3000`), rewrite to `/siteA/...`. This is the path the Visual Builder uses.
2. **Path fallback:** otherwise, if the first path segment is already a valid tenant (e.g. `/siteA/products`), pass it through unchanged.
3. **Default:** otherwise prepend the `default` tenant.

**Examples** (with `ROOT_DOMAIN=localhost`):

- **Subdomain (builder & public):** `siteA.localhost:3000/products` → rewrites to `/siteA/products`
- **Path (public):** `localhost:3000/siteA/products` → passes through as `/siteA/products`
- **Default:** `localhost:3000/products` → rewrites to `/default/products`
- **Unknown host:** `www.localhost:3000/` → rewrites to `/default/`

### 4. `app/[[...path]]/page.tsx` — Main Page Handler

Reads the tenant from the first path segment (inserted/validated by the middleware), reconstructs the Makeswift page path from the remaining segments, creates a tenant-specific Makeswift client via `getApiKey`, and renders the page (or 404).

### 5. `app/api/makeswift/[...makeswift]/route.ts` — Makeswift API Handler

Enables Draft Mode and the Visual Builder. It resolves the tenant from the **host** via `getTenantFromHost`, so the builder — which always connects via a subdomain host URL — gets the correct site's API key.

## 🔄 Request Flow

```
Public (path):     localhost:3000/siteA/products
  └─> middleware: no subdomain, path segment "siteA" is valid → pass through → /siteA/products

Public (subdomain) / Builder: siteA.localhost:3000/products
  └─> middleware: subdomain "siteA" valid → rewrite → /siteA/products

Both → [[...path]]/page.tsx with params.path = ['siteA', 'products']
  └─> getApiKey('siteA') → Site A's API key → fetch '/products' from Site A
```

## 🚀 Adding a New Tenant

1. **Add environment variables** in `.env.local`:

   ```bash
   SITE_C_SUBDOMAIN=siteC
   SITE_C_MAKESWIFT_SITE_API_KEY=your-new-api-key
   ```

2. **Update `env.ts`** — add `SITE_C_SUBDOMAIN` and `SITE_C_MAKESWIFT_SITE_API_KEY` to both `server` and `runtimeEnv`.

3. **Update `lib/makeswift/tenants.ts`** — add `[env.SITE_C_SUBDOMAIN]: env.SITE_C_MAKESWIFT_SITE_API_KEY` to the mapping.

## 🛠️ Development Setup

1. **Install dependencies:**

   ```bash
   pnpm install
   ```

2. **Create `.env.local`** with your tenant configuration (see `.env.example`).

3. **Configure each Makeswift site's host URL** to its subdomain (the builder cannot use a path):

   | Site | Host URL |
   | --- | --- |
   | Default | `http://localhost:3000` |
   | Site A | `http://siteA.localhost:3000` |
   | Site B | `http://siteB.localhost:3000` |

4. **Run the development server:**

   ```bash
   pnpm dev
   ```

5. **Test each tenant** — both routing styles work for public viewing:

   - Default: `http://localhost:3000`
   - Site A (path): `http://localhost:3000/siteA`
   - Site A (subdomain): `http://siteA.localhost:3000`
   - Site B (path): `http://localhost:3000/siteB`
   - Site B (subdomain): `http://siteB.localhost:3000`

   `*.localhost` resolves to `127.0.0.1` automatically in most browsers, so no `/etc/hosts` changes are needed for local development.
