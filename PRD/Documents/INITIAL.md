name: "PRP for HRMS Scaffolding - SvelteKit & Prisma"
description: |
  This document outlines the requirements and implementation plan for scaffolding a modern Human Resource Management System (HRMS) using SvelteKit, Tailwind CSS, PostgreSQL, and Prisma.

## Purpose
Template optimized for AI agents to implement the foundational structure of the HRMS application with sufficient context and self-validation capabilities to achieve working code through iterative refinement.

## Core Principles
1. **Context is King**: Include ALL necessary documentation, examples, and caveats.
2. **Validation Loops**: Provide executable tests/lints the AI can run and fix.
3. **Information Dense**: Use keywords and patterns from the codebase.
4. **Progressive Success**: Start simple, validate, then enhance.
5. **Global rules**: Be sure to follow all rules in CLAUDE.md

---


## Goal
To create the initial project structure for a modern, user-friendly HRMS. This includes setting up the SvelteKit 5 frontend with Tailwind CSS 4, connecting to a PostgreSQL database via the Prisma ORM, and establishing a scalable project layout with foundational components and server-side logic.

## Why
- **Business value**: Establish a strong, modern technical foundation for the HRMS product.
- **User impact**: A well-structured project ensures a performant and reliable user experience from the start.
- **Problems this solves**: Creates a standardized, maintainable, and scalable codebase, preventing technical debt.

## What
- A new SvelteKit project initialized with TypeScript, ESLint, and Prettier.
- Tailwind CSS v4 integrated for styling.
- Prisma initialized and connected to a PostgreSQL database.
- A clear, scalable directory structure.
- A singleton Prisma client for database access.
- Basic validation gates (linting, type-checking).

### Success Criteria
- [x] Project is created and all dependencies are installed.
- [x] The application runs successfully in a development environment.
- [x] Tailwind CSS styles are correctly applied.
- [x] Prisma can connect to the database and run migrations.
- [x] Linting and type-checking pass without errors.

## All Needed Context

### Documentation & References
```yaml
# MUST READ - Include these in your context window
- url: https://svelte.dev/docs/kit
  why: Official SvelteKit documentation. Essential for understanding project structure, routing, and data loading.
  
- url: https://tailwindcss.com/docs/installation
  why: Official Tailwind CSS documentation. Needed for setup and utility-first styling concepts.

- url: https://www.prisma.io/docs/getting-started/setup-prisma/start-from-scratch/postgresql-sveltekit
  why: A specific guide for integrating Prisma with SvelteKit and PostgreSQL. This is the primary reference.

- doc: https://innova.co.th/human-resource-management-system-hrms
  why: Reference for the features and scope of a typical HRMS in the target market.

- doc: https://tigersoft.co.th/solutions/hr/
  why: Another reference for HRMS features.
```

### Current Codebase tree
```bash
# This is a new project, so the tree is minimal.
C:\Develop\SourceCode\_private\gemini_prd\
├───.gemini\
└───PRD\
    ├───Documents\
    ├───Features\
    │   └───INITIAL.md
    └───templates\
        ├───Feature.md
        └───prp_base.md
```

### Desired Codebase tree with files to be added and responsibility of file
```bash
my-hrms-app/
├── prisma/
│   ├── migrations/                 # Database migration history
│   └── schema.prisma               # Defines database schema and models
├── src/
│   ├── lib/
│   │   ├── components/             # Reusable Svelte components (e.g., buttons, inputs)
│   │   │   └── common/
│   │   ├── server/
│   │   │   └── prisma.ts           # Singleton instance of PrismaClient (server-side only)
│   │   └── utils/                  # Utility functions (e.g., formatters, validators)
│   ├── routes/
│   │   ├── +layout.svelte          # Main layout, imports global CSS
│   │   └── +page.svelte            # Application homepage
│   ├── app.css                     # Global CSS file for Tailwind directives
│   └── app.d.ts                    # Global TypeScript declarations
├── static/                         # Static assets like images and fonts
├── tests/                          # Test files (e.g., using Vitest)
├── .env                            # Environment variables (DATABASE_URL)
├── package.json                    # Project dependencies and scripts
├── svelte.config.js                # SvelteKit configuration
├── tailwind.config.js              # Tailwind CSS configuration
└── tsconfig.json                   # TypeScript configuration
```

### Known Gotchas of our codebase & Library Quirks
```typescript
// CRITICAL: PrismaClient should only be instantiated once and used on the server.
// SvelteKit enforces this by preventing `*.server.ts` or `src/lib/server` imports on the client.

// CRITICAL: Environment variables in `.env` are only available on the server by default.
// To expose them to the client, they must be prefixed with `PUBLIC_`.

// NOTE: Tailwind CSS v4 uses a Vite plugin, simplifying setup compared to older versions.
// Ensure `@tailwindcss/vite` is used.
```

## Implementation Blueprint

### list of tasks to be completed to fullfill the PRP in the order they should be completed

```yaml
Task 1: Scaffold SvelteKit Project
  - ACTION: Run `npm create svelte@latest my-hrms-app` in the project root.
  - OPTIONS: Select `SvelteKit App`, `TypeScript`, `ESLint`, `Prettier`.

Task 2: Integrate Tailwind CSS
  - ACTION: `cd my-hrms-app`
  - ACTION: Run `npm install -D tailwindcss@next @tailwindcss/vite@next`
  - ACTION: Run `npx tailwindcss init` to create `tailwind.config.js`
  - MODIFY `svelte.config.js`: Import and add the `tailwindcss()` plugin.
  - CREATE `src/app.css`: Add `@import 'tailwindcss';`
  - MODIFY `src/routes/+layout.svelte`: Add `<script> import '../app.css'; </script>`

Task 3: Setup Prisma and PostgreSQL
  - ACTION: Run `npm install prisma --save-dev` and `npm install @prisma/client`.
  - ACTION: Run `npx prisma init`.
  - MODIFY `prisma/schema.prisma`: Set provider to `postgresql`. Add a sample `User` model.
  - MODIFY `.env`: Set the `DATABASE_URL` for your PostgreSQL instance.
  - ACTION: Run `npx prisma migrate dev --name init` to sync schema with the database.

Task 4: Create Prisma Singleton
  - CREATE `src/lib/server/prisma.ts`:
    - Import `PrismaClient`.
    - Export a single, shared instance: `export const db = new PrismaClient();`

Task 5: Validate Setup
  - ACTION: Run `npm run dev` to start the development server.
  - VERIFY: The default SvelteKit page loads without errors.
  - MODIFY `src/routes/+page.svelte`: Add a simple element with a Tailwind class (e.g., `<h1 class="text-3xl font-bold text-blue-500">Hello HRMS</h1>`).
  - VERIFY: The styling is applied correctly.
```

## Validation Loop

### Level 1: Syntax & Style
```bash
# Run these FIRST - fix any errors before proceeding
npm run lint

# Expected: No errors. If errors, READ the error and fix.
```

### Level 2: Unit Tests (Setup)
```bash
# For now, we ensure the default test setup works.
# In a later PRP, we will add specific tests.
npm install -D vitest
# Add test script to package.json: "test": "vitest"
npm run test

# Expected: Default tests should pass or show no tests found.
```

## Final validation Checklist
- [ ] All setup commands execute without error.
- [ ] `npm run dev` starts the server successfully.
- [ ] The homepage renders with Tailwind CSS styles applied.
- [ ] `npx prisma migrate dev` runs successfully.
- [ ] `npm run lint` passes with no errors.

---

## Anti-Patterns to Avoid
- ❌ Don't import server code (`prisma.ts`) into client-side Svelte components.
- ❌ Don't commit the `.env` file. Use `.env.example` instead.
- ❌ Don't create multiple `PrismaClient` instances. Use the singleton.
- ❌ Don't hardcode database credentials.

---
## Confidence Score
**10/10**

**Justification**: This PRP outlines a standard, well-documented scaffolding process for a popular tech stack. The steps are procedural and based on official documentation and established best practices. The validation gates are clear and simple, ensuring each stage of the setup is successful before proceeding to the next. The risk of failure is extremely low.
