# Pagser

Pagser is a content-sharing platform where users can create, publish, discover, and organize content pages. It includes public user profiles, collections, comments, ratings, reading lists, and analytics-related functionality.

> This README is based on the repository structure provided. Check the package scripts and `packages/server/.env.example` for the exact commands and environment variable names used by your checkout.

## Features

### Content publishing
- Create and edit content pages.
- Save pages as drafts and publish them.
- Support public and private page flows.
- Attach files and images to pages.
- Browse published pages and view individual pages.

### User accounts and profiles
- Register, log in, verify email addresses, and recover passwords.
- Manage profile information and profile photos.
- View public user profiles, including their pages and collections.
- Update account settings, including email and password settings.

### Content discovery and engagement
- Organize pages into collections.
- Share collections and browse collection pages.
- Comment on pages and reply to comments.
- Rate pages.
- Save pages to a read-later list.
- View reading and activity history.

### Creator and platform functionality
- Dashboard and analytics views.
- Subscription and monetization-related areas.
- Email templates for account verification and password reset.
- File and image upload support.

## Repository structure

The project is organized as a monorepo. Its main packages are:

```text
pagser/
├── docs/                       # Documentation assets and screenshots
├── e2e/                        # End-to-end tests
├── packages/
│   ├── common/                 # Shared types, API contracts, utilities
│   ├── reusable/               # Shared React UI components
│   ├── server/                 # Backend API, database, templates and static assets
│   ├── stressor/               # Load/stress testing scripts and fixtures
│   ├── styles/                 # Shared SCSS styles and themes
│   └── web/                    # React frontend application
├── scripts/                    # Deployment and server helper scripts
├── appspec.yml                 # Deployment specification
├── buildspec.yml               # Build specification
├── package.json                # Root package configuration
├── playwright.config.ts        # Playwright configuration
└── README.md
```

### Package responsibilities

| Package | Responsibility |
|---|---|
| `packages/web` | React frontend views, navigation, page editor, profile, library, collections and engagement UI |
| `packages/server` | HTTP server, API routes/controllers, authentication, business logic, database access, email and storage services |
| `packages/common` | Shared API types, request helpers, validation, constants and utilities |
| `packages/reusable` | Reusable form controls, alerts, loading states and modals |
| `packages/styles` | SCSS foundations, components, layouts, page styles and dark theme |
| `packages/stressor` | Load-testing scripts, test fixtures and seed utilities |

## High-level architecture

```mermaid
flowchart TB
    U[User / Browser]
    WEB[React Web Application]
    API[Backend Server and API]
    COMMON[Shared Types and Utilities]
    DB[(PostgreSQL Database)]
    STORAGE[File / Image Storage]
    EMAIL[Email Service]

    U --> WEB
    WEB --> API
    WEB -. shared contracts .-> COMMON
    API -. shared contracts .-> COMMON
    API --> DB
    API --> STORAGE
    API --> EMAIL
```

The frontend communicates with the backend API. The server contains API controllers and services, while database schemas and SQL table definitions live under `packages/server/src/database`. Shared request and API type definitions are maintained in `packages/common`.

## Technology overview

The repository structure indicates the following technologies and components:

- **Language:** TypeScript and JavaScript
- **Frontend:** React
- **Frontend build:** Webpack
- **Styling:** SCSS
- **Backend:** Node.js with a TypeScript server
- **Database:** PostgreSQL (SQL schema and table definitions are included)
- **File storage:** Storage service and upload endpoints; the deployed setup may use object storage
- **Testing:** Playwright end-to-end tests and Mocha-based server tests
- **Process/deployment support:** PM2 ecosystem configuration and deployment/build specification files

Confirm exact framework/library versions in the individual `package.json` files.

## Getting started

### Prerequisites

Install the runtime and tools required by the repository:

- Node.js (use the version expected by the project)
- Yarn or npm, matching the lockfile and package scripts
- PostgreSQL
- Any external services configured in the server environment (for example, email and object storage)

### 1. Clone the repository

```bash
git clone <repository-url>
cd pagser
```

### 2. Install dependencies

The repository includes a root `yarn.lock` and `package-lock.json`. Use the package manager selected by your project setup and avoid mixing package managers in the same install.

For Yarn:

```bash
yarn install
```

For npm:

```bash
npm install
```

### 3. Configure environment variables

Start with the server example environment file:

```bash
cp packages/server/.env.example packages/server/.env
```

Edit `packages/server/.env` and provide the values required by your environment, including database connection details and any configured authentication, email, or storage credentials.

Do not commit `.env` files, credentials, access keys, tokens, or private certificates.

### 4. Configure the database

Create a PostgreSQL database for the application and configure the connection details in the server environment file.

The server's database-related files are located at:

```text
packages/server/src/database/
├── schema.ts
├── types.ts
├── seed.ts
├── triggers.sql
└── tables/
```

Review the project's existing database setup instructions and scripts before applying schema or seed operations. Do not run test database setup scripts against a production database.

### 5. Run the application

The exact development and production commands are defined in the root and package-level `package.json` files. Inspect the available scripts before running them:

```bash
cat package.json
cat packages/server/package.json
cat packages/web/package.json
```

Run the relevant development command from the package or workspace specified by those scripts.

## Testing

### Backend tests

The backend test suite is located in:

```text
packages/server/__tests__/
```

It includes tests for authentication, pages, collections, comments, profiles, ratings, read-later functionality, history, settings, subscriptions and related API behavior.

### End-to-end tests

Playwright test files are located in:

```text
e2e/
```

The repository also contains a root `playwright.config.ts`.

### Load testing

Load-testing utilities and fixtures are located in:

```text
packages/stressor/
```

Review the scripts and configuration in that package before running a test. Run stress tests only against an environment you own or are authorized to test.

## Deployment

The repository contains deployment-related files:

- `appspec.yml`
- `buildspec.yml`
- `scripts/before_install.sh`
- `scripts/start_server.sh`
- `scripts/stop_server.sh`
- `scripts/get-logs.sh`
- `packages/server/ecosystem.config.cjs`

The server package includes a PM2 ecosystem configuration. Review the deployment scripts and environment configuration before deploying; deployment commands and infrastructure requirements can vary by environment.

## API documentation

The backend exposes API documentation through its Swagger specification:

```text
packages/server/src/swagger.yml
```

When the server is running, the application logs indicate an API documentation endpoint at:

```text
/api-docs
```

Use the host and port configured for your local or deployed server.

## Screenshots

The repository includes screenshots and visual assets under `docs/readme-images/`, including examples of login and email verification, page creation and viewing, collections, public profiles, and profile photo upload.

You can add screenshots to this README using relative paths, for example:

```markdown
![Pagser login](docs/readme-images/login.png)
```

## Security notes

- Keep secrets in environment variables; never commit `.env` files.
- Use least-privilege IAM permissions for object storage.
- Keep private object storage private. If images are intended to be public, serve them through a deliberately configured public delivery layer such as a CDN rather than unintentionally exposing the storage bucket.
- Validate and authorize upload, edit, delete, and publishing operations on the backend.
- Use HTTPS in deployed environments.
- Keep test and development credentials separate from production credentials.

## Contributing

1. Create a branch for your change.
2. Keep changes scoped to the relevant package.
3. Add or update tests for changed behavior.
4. Run the applicable test and formatting scripts defined in the package configuration.
5. Open a pull request with a clear description of the change.

## License

No license information was identified in the supplied repository structure. Add the project's chosen license and a `LICENSE` file before distributing the project.
