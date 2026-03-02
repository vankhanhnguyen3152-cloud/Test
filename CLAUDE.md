<!-- nx configuration start-->
<!-- Leave the start & end comments to automatically receive updates. -->

# General Guidelines for working with Nx

- For navigating/exploring the workspace, invoke the `nx-workspace` skill first - it has patterns for querying projects, targets, and dependencies
- When running tasks (for example build, lint, test, e2e, etc.), always prefer running the task through `nx` (i.e. `nx run`, `nx run-many`, `nx affected`) instead of using the underlying tooling directly
- Prefix nx commands with the workspace's package manager (e.g., `pnpm nx build`, `npm exec nx test`) - avoids using globally installed CLI
- You have access to the Nx MCP server and its tools, use them to help the user
- For Nx plugin best practices, check `node_modules/@nx/<plugin>/PLUGIN.md`. Not all plugins have this file - proceed without it if unavailable.
- NEVER guess CLI flags - always check nx_docs or `--help` first when unsure

## Scaffolding & Generators

- For scaffolding tasks (creating apps, libs, project structure, setup), ALWAYS invoke the `nx-generate` skill FIRST before exploring or calling MCP tools

## When to use nx_docs

- USE for: advanced config options, unfamiliar flags, migration guides, plugin configuration, edge cases
- DON'T USE for: basic generator syntax (`nx g @nx/react:app`), standard commands, things you already know
- The `nx-generate` skill handles generator discovery internally - don't call nx_docs just to look up generator syntax

<!-- nx configuration end-->

---

# Codebase Overview

This is an **Nx monorepo** showcasing a production-ready React e-commerce application with a Node.js backend. The stack is:

- **Frontend**: React 19, React Router v6, Vite, Vitest
- **Backend**: Express 4 (Node.js), esbuild
- **Testing**: Vitest (unit), Playwright (E2E), Testing Library
- **Tooling**: Nx 22, TypeScript 5.9, ESLint 9, Prettier
- **Package manager**: npm (npm workspaces)

## Project Structure

```
├── apps/
│   ├── shop/           [scope:shop]   React e-commerce SPA (port 4200)
│   ├── shop-e2e/                      Playwright E2E tests for shop
│   └── api/            [scope:api]    Express REST API (port 3333)
├── libs/
│   ├── shop/
│   │   ├── feature-products/          [scope:shop, type:feature]  Product listing page
│   │   ├── feature-product-detail/    [scope:shop, type:feature]  Product detail page
│   │   ├── data/                      [scope:shop, type:data]     React hooks for API calls
│   │   └── shared-ui/                 [scope:shop, type:ui]       Reusable UI components
│   ├── api/
│   │   └── products/   [scope:api]    ProductsService (in-memory data store)
│   └── shared/
│       ├── models/     [scope:shared, type:data]  TypeScript interfaces shared by all
│       └── test-utils/ [scope:shared]             Test helpers (renderWithRouter, mock data)
├── nx.json              Nx configuration and plugin settings
├── tsconfig.base.json   Strict TypeScript base config
├── tsconfig.json        Workspace-level TypeScript config
├── eslint.config.mjs    ESLint flat config with module boundary rules
├── vitest.workspace.ts  Vitest workspace glob
└── package.json         npm workspaces root (org name: @org/source)
```

## Applications

### `apps/shop` — `@org/shop`
React SPA served at `http://localhost:4200`. Built with Vite + React Router v6.

- Entry: `apps/shop/src/main.tsx`
- Root component: `apps/shop/src/app/app.tsx`
- Routes: `/products` (product list), `/products/:id` (product detail), `/` redirects to `/products`
- Feature components are **lazy-loaded** via `React.lazy` + `Suspense`
- Configured to auto-start `@org/api:serve` when `serve` or `dev` targets run

### `apps/api` — `@org/api`
Express REST API served at `http://localhost:3333`. Built with esbuild to CJS format.

- Entry: `apps/api/src/main.ts`
- CORS is open (all origins) for local development
- Endpoints:
  - `GET /api/products` — paginated product list, supports query params: `category`, `minPrice`, `maxPrice`, `inStock`, `searchTerm`, `page`, `pageSize`
  - `GET /api/products/categories` — list of unique categories
  - `GET /api/products/:id` — single product by ID
- All responses use `ApiResponse<T>` envelope: `{ data, success, error? }`
- Data is currently in-memory (hardcoded in `ProductsService`)

### `apps/shop-e2e`
Playwright E2E tests targeting the shop app. Runs against `http://localhost:4200` (or `BASE_URL` env var). Uses Chromium by default.

Test files: `navigation-flow.spec.ts`, `product-detail.spec.ts`, `product-listing.spec.ts`, `shop-homepage.spec.ts`

## Libraries

### `@org/models` — `libs/shared/models`
Core TypeScript interfaces shared across the entire workspace. **No dependencies on other libs.**

Exports: `Product`, `ApiResponse<T>`, `PaginatedResponse<T>`, `ProductFilter`

### `@org/api-products` — `libs/api/products`
Contains `ProductsService` class with in-memory product data (12 products across categories: Electronics, Clothing, Sports, Home & Kitchen, Accessories). Provides `getProducts()`, `getProductById()`, `getCategories()`.

### `@org/shop-data` — `libs/shop/data`
React hooks for fetching data from the API at `http://localhost:3333/api`.

Exports:
- `useProducts(filter?, page?, pageSize?)` — paginated product list with loading/error state
- `useProduct(id)` — single product by ID
- `useCategories()` — category list

### `@org/shop-feature-products` — `libs/shop/feature-products`
`ProductList` component with search input, category dropdown, in-stock checkbox filter, and pagination controls.

### `@org/shop-feature-product-detail` — `libs/shop/feature-product-detail`
`ProductDetail` component for the single product view.

### `@org/shop-shared-ui` — `libs/shop/shared-ui`
Reusable presentational components:
- `ProductCard` — individual product card
- `ProductGrid` — grid layout for multiple cards
- `LoadingSpinner` — loading state indicator
- `ErrorMessage` — error display with optional retry callback

### `@org/shared-test-utils` — `libs/shared/test-utils`
Testing utilities:
- `renderWithRouter` (also exported as `render`) — wraps components in `BrowserRouter` for tests that use React Router
- Mock data helpers

## Common Commands

```bash
# Development
npx nx serve shop          # Starts shop (auto-starts api concurrently)
npx nx serve api           # Starts API only

# Building
npx nx build shop          # Build React app (Vite)
npx nx build api           # Build API (esbuild → CJS)
npx nx run-many -t build   # Build all projects

# Testing
npx nx test shop-data                  # Test a specific lib
npx nx run-many -t test                # Test all libs/apps
npx nx e2e shop-e2e                    # Run Playwright E2E tests
npx nx e2e-ci shop-e2e                 # E2E in CI mode

# Code quality
npx nx lint shop-feature-products      # Lint one project
npx nx run-many -t lint                # Lint all
npx nx run-many -t typecheck           # Typecheck all

# Nx affected (CI-efficient)
npx nx affected -t build               # Build only changed projects
npx nx affected -t test                # Test only affected

# Visualization
npx nx graph                           # Interactive dependency graph
npx nx show project shop --web         # View project details
```

## Module Boundary Rules

Enforced by `@nx/enforce-module-boundaries` in `eslint.config.mjs`. Tags define allowed dependencies:

| Library / App            | Tags                         | May import from              |
|--------------------------|------------------------------|------------------------------|
| `shop` app               | `scope:shop`                 | `scope:shop`, `scope:shared` |
| `api` app                | `scope:api`                  | `scope:api`, `scope:shared`  |
| `feature-products`       | `scope:shop`, `type:feature` | `scope:shop`, `scope:shared` |
| `feature-product-detail` | `scope:shop`, `type:feature` | `scope:shop`, `scope:shared` |
| `shop-data`              | `scope:shop`, `type:data`    | `scope:shared`               |
| `shop-shared-ui`         | `scope:shop`, `type:ui`      | `scope:shared`               |
| `api-products`           | `scope:api`                  | `scope:api`, `scope:shared`  |
| `models`                 | `scope:shared`, `type:data`  | (none — base library)        |
| `test-utils`             | `scope:shared`               | `scope:shared`               |

**Do not import across scope boundaries** (e.g., `scope:api` libs into `scope:shop` or vice versa).

## TypeScript Configuration

`tsconfig.base.json` enforces strict TypeScript:
- `strict: true`, `noUnusedLocals`, `noImplicitReturns`, `noImplicitOverride`
- `moduleResolution: "bundler"`, `module: "esnext"`, `target: "es2022"`
- `isolatedModules: true`

Each project has its own `tsconfig.json` extending the base. Libraries use `tsconfig.lib.json` for source and `tsconfig.spec.json` for tests.

## Testing Conventions

- **Unit tests**: Use Vitest + Testing Library. Test files are colocated as `*.spec.ts` / `*.spec.tsx` next to their source.
- **React component tests**: Import `render` from `@org/shared-test-utils` (not directly from `@testing-library/react`) — this wraps components in `BrowserRouter` automatically.
- **API tests**: Use `supertest` for HTTP-level integration tests.
- **E2E**: Playwright specs live in `apps/shop-e2e/src/`. The playwright config auto-starts `npx nx run @org/shop:preview` as webServer.

## CI/CD

GitHub Actions workflow at `.github/workflows/ci.yml`:
- Triggers on push to `main` and all PRs
- Runs: `lint`, `test`, `build`, `typecheck`, `e2e` via `nx run-many`
- Uses Nx Cloud for distributed task execution across 3 agents
- Includes `npx nx fix-ci` (self-healing CI) as a final step

## Code Style & Conventions

- **Formatting**: Prettier with default settings (`.prettierrc` contains `{}`)
- **CSS**: Plain CSS modules (`.module.css`) for component styles; global styles in `app.css`
- **Imports**: Use `@org/<lib-name>` package paths (not relative paths) for cross-library imports
- **Naming**: kebab-case for files and directories; PascalCase for React components; camelCase for hooks prefixed with `use`
- **Component pattern**: Feature libs export a single primary component from `src/index.ts`; UI lib exports all components from the same index
- **API response**: Always wrap in `ApiResponse<T>` with `{ data, success, error? }` shape

## Generating New Code

```bash
# New React app
npx nx g @nx/react:app my-app

# New React library
npx nx g @nx/react:lib my-lib

# New React component inside a lib
npx nx g @nx/react:component my-component --project=my-lib

# New Node library
npx nx g @nx/node:lib my-api-lib
```

Default generator settings (from `nx.json`):
- React apps/libs use: `bundler: vite`, `linter: eslint`, `unitTestRunner: vitest`, `style: css`
- Use `babel: true` for applications
