# DevTracker

An issue tracker organized around workspaces, projects, and tickets. A React and Vite client uses a TypeScript Express API backed by MongoDB. Shared Zod schemas keep request validation and types in the same npm workspace.

- **Tickets** track status, assignment, and comments.
- **Workspaces** group projects and users with role-based permissions and invitations.
- **Notifications** surface activity in the client.

## Local setup

Use Node.js 22, npm, and a MongoDB instance you control. From the repository root, install from the workspace lockfile:

```bash
npm ci
cp server/.env.example server/.env
cp client/.env.example client/.env.local
```

On PowerShell, use `Copy-Item` in place of `cp`. Set the database URI and distinct JWT secrets in `server/.env`. The client defaults to the local API. Email delivery depends on separate mail configuration.

```bash
npm run build --workspace shared
npm run dev
```

Open the frontend at `http://localhost:5173`. With MongoDB running, the API starts on `http://localhost:5000`. Its health endpoint is `/api/health` and the OpenAPI interface is `/api/docs`.

## Build and type-check

```bash
npm run build
npm run build --workspace server
npm run build --workspace client
```

The root build checks the shared and server TypeScript projects. The server workspace build also resolves aliases in its emitted JavaScript. The client workspace build type-checks and creates a Vite bundle. These checks require no database or mail service.

## Verification

Verified on Windows with Node.js 23.11.0 and npm 10.9.2. All commands ran from the workspace root.

| Check | Observed result |
|---|---|
| `npm ci` | Installed 490 packages from the root lockfile |
| `npm run build` | Shared and server TypeScript build passed |
| `npm run build --workspace server` | Server build and runtime alias rewrite passed |
| `npm run build --workspace client` | Type checking and the Vite production build passed, producing `client/dist` |
| Compiled Express app initialization | The app factory initialized without opening a database connection |

The install emitted dependency deprecation notices, and the client build reported stale browser data. Database-backed routes, browser workflows, and email delivery were outside this check.

## Repository layout

| Workspace | Responsibilities |
|---|---|
| [client/](client/) | React pages, ticket workflows, API client |
| [server/](server/) | Express routes, authentication, services, and MongoDB models |
| [shared/](shared/) | Shared validation schemas and types |

See the [deployment reference](DEPLOYMENT_QUICK_REFERENCE.md) for build commands and service configuration.
