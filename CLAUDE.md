# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a TanStack Start application - a full-stack React framework built on TanStack Router with SSR capabilities, server functions, and type-safe API routes. The project uses Bun as the package manager and runtime.

## Essential Commands

### Development
```bash
bun install                 # Install dependencies
bun --bun run dev           # Start development server on port 3000
bun --bun run build         # Build for production
bun --bun run serve         # Preview production build
```

### Testing & Code Quality
```bash
bun --bun run test          # Run all tests with Vitest
bun --bun run lint          # Lint code with Biome
bun --bun run format        # Format code with Biome
bun --bun run check         # Run both linting and formatting checks
```

### Database (Drizzle ORM with PostgreSQL)
```bash
bun --bun run db:generate   # Generate migration files from schema changes
bun --bun run db:migrate    # Run migrations
bun --bun run db:push       # Push schema changes directly to DB
bun --bun run db:pull       # Pull schema from DB
bun --bun run db:studio     # Launch Drizzle Studio (DB GUI)
```

**Important**: Database connection requires a `DATABASE_URL` environment variable set in `.env` file.

## Architecture Overview

### Tech Stack Core
- **Framework**: TanStack Start (SSR-enabled React framework)
- **Router**: TanStack Router (file-based routing)
- **Database**: PostgreSQL via Drizzle ORM
- **Styling**: Tailwind CSS v4
- **State Management**: TanStack Query for server state, TanStack DB for local collections
- **Forms**: TanStack Form
- **Tables**: TanStack Table
- **Build Tool**: Vite
- **Runtime**: Bun
- **Code Quality**: Biome (linting + formatting)
- **Testing**: Vitest with React Testing Library

### Project Structure

```
src/
├── components/          # React components
├── routes/              # File-based routes (auto-generated route tree)
│   ├── __root.tsx      # Root layout with header, devtools
│   ├── index.tsx       # Home page route
│   └── demo/           # Demo routes (can be deleted)
├── db/
│   ├── schema.ts       # Drizzle schema definitions
│   └── index.ts        # Database client instance
├── db-collections/     # TanStack DB local collections
├── integrations/
│   └── tanstack-query/ # Query client setup and provider
├── hooks/              # Custom React hooks
├── data/               # Static/demo data
└── router.tsx          # Router configuration with SSR-Query integration
```

### Routing System

- **File-based routing**: Routes are defined as files in `src/routes/`
- **Route tree**: Auto-generated in `src/routeTree.gen.ts` (excluded from Biome checks)
- **Root layout**: `src/routes/__root.tsx` defines the shell component with header and devtools
- **Route context**: All routes have access to `QueryClient` via context
- **Path aliases**: `@/*` maps to `./src/*` (configured in tsconfig.json and vite.config.ts)

### Data Layer

**Database (Drizzle)**:
- Schema defined in `src/db/schema.ts`
- DB client exported from `src/db/index.ts`
- Uses PostgreSQL with node-postgres driver
- Migrations stored in `./drizzle/` directory

**TanStack Query**:
- Query client created and provided via `src/integrations/tanstack-query/root-provider.tsx`
- Integrated with router for SSR via `setupRouterSsrQueryIntegration`
- Query client available in route context for loaders and components

**TanStack DB**:
- Local-only collections for client-side state
- Example: `messagesCollection` in `src/db-collections/index.ts`

### SSR & Server Functions

- **Router configuration**: Set up in `src/router.tsx` with SSR-Query integration
- **Shell component**: Defined in `__root.tsx` for full document rendering
- **Server functions**: Can be defined using TanStack Start's server function pattern
- **API routes**: Define API endpoints in route files (e.g., `api.names.ts`)

## Code Style

- **Formatter**: Biome with tabs for indentation
- **Quotes**: Double quotes for JavaScript/TypeScript
- **Import organization**: Auto-organize on save (Biome assist actions)
- **Files in scope**: `src/**/*`, `.vscode/**/*`, `index.html`, `vite.config.js`
- **Excluded files**: `src/routeTree.gen.ts`, `src/styles.css`

## Key Patterns

### Creating a New Route
1. Add a file in `src/routes/` (e.g., `about.tsx`)
2. Export a route using `createFileRoute(path)`
3. Route tree regenerates automatically
4. Use `Link` component from `@tanstack/react-router` for navigation

### Database Queries
- Access DB via `db` export from `src/db/index.ts`
- Schema types auto-inferred from Drizzle schema
- Use server functions or API routes for database operations

### Environment Variables
- Loaded via dotenv in both `drizzle.config.ts` and `src/db/index.ts`
- Required: `DATABASE_URL` for PostgreSQL connection

## Demo Files

Files and routes prefixed with `demo` are examples and can be safely deleted. They demonstrate TanStack Start features like SSR modes, server functions, API routes, forms, tables, and database integration.
