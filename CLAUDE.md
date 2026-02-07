# CLAUDE.md — AI Assistant Guide for ett_dashboardfront

## Project Overview

**ett_dashboardfront** is a dashboard frontend application. This repository is currently in its initial setup phase — no source code has been committed yet. This document establishes conventions and expectations for AI assistants working on this codebase.

> **Status:** New repository — no source code, build config, or dependencies yet.

---

## Repository Info

- **Repository:** data-campos/ett_dashboardfront
- **Remote:** Hosted on a Git server (proxied locally)
- **Default branch:** To be established (likely `main` or `master`)

---

## Getting Started (once code is added)

```bash
# Install dependencies
npm install       # or: yarn install / pnpm install

# Start dev server
npm run dev       # or: yarn dev / pnpm dev

# Build for production
npm run build

# Run tests
npm test

# Lint
npm run lint
```

> Update this section once the tech stack and scripts are finalized.

---

## Tech Stack (anticipated)

Update this section as the project takes shape. Common choices for a dashboard frontend:

| Layer             | Technology             | Notes                          |
|-------------------|------------------------|--------------------------------|
| Framework         | React / Vue / Angular  | TBD                            |
| Language          | TypeScript             | Preferred for type safety      |
| Build Tool        | Vite / Webpack         | TBD                            |
| Styling           | Tailwind / CSS Modules | TBD                            |
| State Management  | Redux / Zustand / Pinia| TBD                            |
| HTTP Client       | Axios / Fetch          | TBD                            |
| Testing           | Vitest / Jest          | TBD                            |
| Linting           | ESLint + Prettier      | TBD                            |

---

## Project Structure (template)

Once code is added, the structure should follow a pattern like:

```
ett_dashboardfront/
├── CLAUDE.md              # This file — AI assistant guide
├── README.md              # Project documentation
├── package.json           # Dependencies and scripts
├── tsconfig.json          # TypeScript configuration
├── vite.config.ts         # Build tool configuration
├── .env.example           # Environment variable template
├── .eslintrc.*            # Linting rules
├── .prettierrc            # Formatting rules
├── public/                # Static assets
├── src/
│   ├── main.ts            # Application entry point
│   ├── App.tsx            # Root component
│   ├── assets/            # Images, fonts, static files
│   ├── components/        # Reusable UI components
│   ├── pages/             # Page-level components / views
│   ├── layouts/           # Layout wrappers
│   ├── hooks/             # Custom hooks (React) or composables (Vue)
│   ├── services/          # API service layer
│   ├── store/             # State management
│   ├── types/             # TypeScript type definitions
│   ├── utils/             # Utility functions
│   ├── router/            # Routing configuration
│   └── styles/            # Global styles
└── tests/                 # Test files
```

> Update this tree once the actual structure is in place.

---

## Development Conventions

### Git Workflow

- **Branch naming:** Feature branches should use descriptive names (e.g., `feature/user-dashboard`, `fix/login-redirect`)
- **Commit messages:** Use clear, imperative-mood messages (e.g., "Add user metrics chart", "Fix token refresh logic")
- **Never force-push** to shared branches
- **Keep commits atomic:** One logical change per commit

### Code Style

- Use TypeScript for all new code (avoid `any` where possible)
- Follow the project's ESLint and Prettier configuration
- Use meaningful, descriptive names for variables, functions, and components
- Prefer named exports over default exports for better refactoring support
- Keep components small and focused on a single responsibility

### File Naming

- Components: `PascalCase.tsx` (e.g., `UserCard.tsx`)
- Utilities/helpers: `camelCase.ts` (e.g., `formatDate.ts`)
- Types: `camelCase.ts` or `PascalCase.ts` in `types/` directory
- Tests: `<filename>.test.ts` or `<filename>.spec.ts`
- Styles: Match the component name (e.g., `UserCard.module.css`)

### API Integration

- All API calls should go through a centralized service layer (`src/services/`)
- Use environment variables for API base URLs — never hardcode them
- Handle errors consistently with shared error-handling utilities
- Use TypeScript interfaces for API request/response shapes

### State Management

- Keep global state minimal — prefer local component state when possible
- Use the project's chosen state management library for shared/cross-component state
- Avoid duplicating server state in client state (consider data-fetching libraries)

### Testing

- Write tests for business logic and critical user flows
- Co-locate test files with source files or mirror the `src/` structure in `tests/`
- Use descriptive test names that explain the expected behavior

---

## AI Assistant Guidelines

### Before Making Changes

1. **Read before editing** — Always read a file before modifying it
2. **Understand the context** — Check related files, imports, and usages
3. **Follow existing patterns** — Match the style and conventions already in the codebase
4. **Don't over-engineer** — Only make changes that are directly requested or clearly necessary

### When Writing Code

- Match the existing code style exactly (indentation, quotes, semicolons, etc.)
- Do not add unnecessary comments, docstrings, or type annotations to untouched code
- Keep changes minimal and focused — avoid "drive-by" refactors
- Do not introduce new dependencies without explicit approval
- Validate that imports exist before adding them

### When Committing

- Stage only the files relevant to the change
- Write clear commit messages explaining "why", not just "what"
- Never commit `.env` files, credentials, or secrets
- Run linting and tests before committing when available

### Security

- Never hardcode secrets, API keys, or tokens
- Validate user inputs at system boundaries
- Be aware of XSS, injection, and other OWASP Top 10 vulnerabilities
- Use environment variables for all configuration that varies by environment

---

## Environment Variables

Document environment variables here as they are added:

| Variable          | Description              | Required | Default |
|-------------------|--------------------------|----------|---------|
| `VITE_API_URL`    | Backend API base URL     | Yes      | —       |

> Update this table as new variables are introduced.

---

## Common Tasks Reference

| Task                    | Command              |
|-------------------------|----------------------|
| Install dependencies    | `npm install`        |
| Start dev server        | `npm run dev`        |
| Build for production    | `npm run build`      |
| Run tests               | `npm test`           |
| Lint code               | `npm run lint`       |
| Format code             | `npm run format`     |

> Update commands once `package.json` scripts are defined.

---

## Troubleshooting

### Common Issues

- **Port already in use:** Kill the process using the port or change the dev server port in config
- **Module not found:** Run `npm install` to ensure dependencies are up to date
- **TypeScript errors:** Check `tsconfig.json` and ensure all types are properly imported
- **CORS issues:** Verify the API base URL and proxy configuration

---

*This file should be updated as the project evolves. Keep it concise and accurate.*
