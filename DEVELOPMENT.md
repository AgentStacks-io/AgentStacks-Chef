# Development

Below is a guide for the development and release processes of AgentStacks. This is a fork of Chef by Convex, and many workflows are adapted from the original project.

**Note:** AgentStacks is currently transitioning from Convex backend to a custom backend stack. Development workflows may change as we complete Phase 1B and Phase 2 of the migration plan.

## Branch Strategy

- `main`: default branch, make PRs against this
- `staging`: staging environment (when deployed)
- `release`: production releases

## One-time Setup

```
git clone https://github.com/agentstacks-io/agentstacks-chef.git
cd agentstacks-chef
nvm install
nvm use
npm install -g pnpm
pnpm i
npx vercel link --scope your-vercel-scope --project agentstacks-chef -y
npx vercel env pull
echo 'VITE_CONVEX_URL=placeholder' >> .env.local
npx convex dev --configure existing --team your-team --project agentstacks --once
```

**Explanation:**
- Clone the repository (renamed from `chef` to `agentstacks-chef`)
- We use Node.js version 20+ for development
- This project uses `pnpm` instead of `npm`
- Download `.env.local` from Vercel for environment variables
- Add `VITE_CONVEX_URL` placeholder (required for Convex CLI)
- Connect to your Convex project for development (will be replaced with custom backend in Phase 2)

### Developing

```
pnpm i
pnpm run dev

# and in another terminal,

npx convex dev

# now visit http://127.0.0.1:5173
# make sure to use this port and 127.0.0.1 instead of localhost as the hostname, it's been specifically listed in our WorkOS application.
# Wait a few seconds, and then RELOAD THE PAGE! Unfortunately this is currently required
# to use the hot-reloading dev server.
```

### Submitting PRs

Probably set up an editor plugin for running prettier on save.

We have a commit queue that blocks on tests, formatting, lints and typechecking.
Run `pnpm run lint:fix` for lints and formatting, `pnpm run test`for tests (or skip this,
there are very few tests so you're unlikely to break any), and `pnpm run typecheck` for typechecking.

Hit "Merge when ready" on your own PR once it's ready.

We have deploy previews, click the link on
your PR or push a branch and go to your Vercel deployments dashboard
to find your preview deploy.

Test your work, we don't have e2e tests.

### Deploy Process

Push from main to staging whenever it makes sense, it's not a protected branch on GitHub.

```
git checkout main
git pull
git push origin main:staging
```

For production releases:
1. Create a PR from staging to release
2. Run tests and validation checks
3. Verify all checks pass before merging
4. Merge the staging branch into release:

```
git checkout staging
git pull
git push origin staging:release
```

**Note:** Deployment processes will evolve as we migrate from Convex to the custom backend stack.

### Auth

**Current State (Phase 1):** AgentStacks uses Convex authentication through WorkOS during Phase 1 migration.

**Future State (Phase 2+):** Will migrate to custom authentication system integrated with TruthOS.

**Development Setup:**
- Users sign in with their Convex account through WorkOS (during Phase 1)
- Set up your own WorkOS application for local development
- Required environment variables in `.env.local`:
  - `VITE_WORKOS_CLIENT_ID=<your-client-id>`
  - `VITE_WORKOS_REDIRECT_URI=http://127.0.0.1:5173`
  - `VITE_WORKOS_API_HOSTNAME=apiauth.convex.dev`

### Developing Against Local Backend

**Note:** This section will be updated as we complete Phase 1B (PostgreSQL migration) and Phase 2 (full backend migration).

Currently, development uses Convex backend. Future development will target the custom backend stack.

# Working on the template

There are a few steps to iterating on the template.

Run `npm run rebuild-template` for directions.

# Debugging

We include source maps in production so you should be able to poke around in production.

There are a few global variables available for debugging too:

- `chefWebContainer` is the unix-ish container in which tooling and code runs (legacy name, will be updated)
- `chefMessages` is the raw messages (legacy name, will be updated)
- `chefParsedMessages` is similar (legacy name, will be updated)
- `chefSentryEnabled` is whether Sentry is currently enabled
- `chefSetLogLevel()` can be called with log levels like `"debug"` or `"info"` to get more console logging. `"tracing"` is usually too much.
- `chefAssertAdmin()` enables admin features (after checking admin permissions)

**Note:** Some debug variable names still reference "chef" for backward compatibility. These will be updated in future phases.
