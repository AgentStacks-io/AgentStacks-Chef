<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./public/github-header-dark.svg">
    <img alt="AgentStacks" src="./public/github-header-light.svg" width="600">
  </picture>
</p>

AgentStacks is a multi-agent orchestration platform that builds full-stack web apps with specialized agent teams. It builds apps with a built-in database, zero config auth, file uploads, real-time UIs, and background workflows.

---

**AgentStacks is a fork of [Chef](https://github.com/get-convex/chef) by Convex.**

We're grateful to the Convex team for creating such a powerful foundation for multi-agent orchestration. AgentStacks extends Chef with specialized agent teams, custom backend integrations, and cloud compute orchestration.

[![Powered by Chef](https://img.shields.io/badge/Powered%20by-Chef-blue)](https://github.com/get-convex/chef)

---

AgentStacks's capabilities are enabled by being built on top of [Convex](https://convex.dev), the open-source reactive database designed to make life easy for web app developers. The "magic" in AgentStacks is just the fact that it's using Convex's APIs, which are an ideal fit for codegen.

Development of AgentStacks is led by Vessels Publishing LLC. We
[welcome bug fixes](./CONTRIBUTING.md) and
love receiving feedback.

This project is a fork of the `stable` branch of [bolt.diy](https://github.com/stackblitz-labs/bolt.diy).

## Getting Started

The easiest way to build with AgentStacks is to run it locally following the guide below.

> [!IMPORTANT]
> AgentStacks is provided as-is, using an authentication configuration specific to Convex's internal control plane that manages user accounts.

If you are planning on developing a fork of AgentStacks for production use or re-distribution, your fork will need to replace the existing authentication system with your own. We recommend using the [OAuth Authorization Code Grant](https://docs.convex.dev/platform-apis/oauth-applications#implementing-oauth) flow to authorize access to Convex teams or projects. [Read more about available Platform APIs](https://docs.convex.dev/platform-apis).

AgentStacks is easy to use for local development without changes. Read on for instructions for using AgentStacks locally.

### Running Locally

Note: This will use the hosted Convex control plane to provision Convex projects. However, AgentStacks tokens used in this enviroment will not count towards usage in your Convex account.

**1. Clone the project**

Clone the GitHub repository and `cd` into the directory by running the following commands:

```bash
git clone https://github.com/agentstacks-io/agentstacks-chef.git
cd agentstacks-chef
```

**2. Set up local environment**

Run the following commands in your terminal:

```bash
nvm install
nvm use
npm install -g pnpm
pnpm i
echo 'VITE_CONVEX_URL=placeholder' >> .env.local
npx convex dev --once # follow the steps to create a Convex project in your team
```

Note: `nvm` only works on Mac and Linux. If you are using Windows, you may have to find an alternative.

**3. Set up AgentStacks OAuth application**

Go to the Convex [dashboard](https://dashboard.convex.dev/team/settings/applications/oauth-apps) and create an OAuth application. The team you use to create the application will be the only team you can sign-in with on local AgentStacks. Redirect URIs will not matter, but you can set one to http://127.0.0.1:5173 (or whatever port you’ll run the AgentStacks UI on) so that the form can be submitted.

**4. Set up Convex deployment**

Use `npx convex dashboard` to open the Convex [dashboard](https://dashboard.convex.dev) and go to Settings → Environment Variables. Then, set the following environment variables:

```env
BIG_BRAIN_HOST=https://api.convex.dev
CONVEX_OAUTH_CLIENT_ID=<value from oauth setup>
CONVEX_OAUTH_CLIENT_SECRET=<value from oauth setup>
WORKOS_CLIENT_ID=<value from .env.development>
```

**5. Add API keys for model providers**

Add any of the following API keys in your `.env.local` to enable code generation:

```env
ANTHROPIC_API_KEY=<your api key>
GOOGLE_API_KEY=<your api key>
OPENAI_API_KEY=<your api key>
XAI_API_KEY=<your api key>
```

Note: You can also add your own API keys through the AgentStacks settings page.

**6. Run AgentStacks backend and frontend**

Run the following commands in your terminal:

```bash
pnpm run dev

## in another terminal
npx convex dev
```

Congratulations, you now have AgentStacks running locally! You can log in to AgentStacks with your existing Convex account.

Note: AgentStacks is accessible at http://127.0.0.1:{port}/ and will not work properly on http://localhost:{port}/.

## Repository Layout

- `app/` contains all of the client side code and some serverless APIs.

  - `components/` defines the UI components
  - `lib/` contains client-side logic for syncing local state with the server
  - `routes/` defines some client and server routes

- `agentstacks-agent/` handles the agentic loop by injecting system prompts, defining tools, and calling out to model providers. (Renamed from `chef-agent/`)

- `agentstacks-shot/` defines a CLI interface for interacting with the AgentStacks webapp. (Renamed from `chefshot/`)

- `convex/` contains the database that stores chats and user metadata.

- `template/` contains the template that we use to start all AgentStacks projects.

- `test-kitchen/` contains a test harness for the AgentStacks agent loop.

## Attribution

This project is a fork of Chef by Convex. See [ATTRIBUTION.md](./ATTRIBUTION.md) for full details.

## License

Apache-2.0 - see [LICENSE](./LICENSE)

Copyright 2025 Vessels Publishing LLC  
Original work Copyright Convex, Inc.
