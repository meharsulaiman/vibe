<div align="center">

<img src="public/logo.svg" alt="Vibe logo" width="72" height="72" />

# Vibe

### Build web apps by chatting with AI

Describe an app and a coding agent builds it in a live sandbox. Preview it, read the code, and keep asking for changes.

**[Try the live demo](https://vibe-ten-cyan.vercel.app)**

</div>

## Features

- **Prompt to app**: describe what you want, or start from a template such as a Netflix clone, a kanban board or a Spotify clone.
- **Live preview**: every result runs in its own cloud sandbox, a Next.js app with shadcn/ui, so you can click through it right away.
- **Code view**: browse the generated files in a file tree with syntax highlighting.
- **Keep iterating**: follow-up messages build on the latest result, and every version stays in the project.
- **Accounts and plans**: sign in with Clerk. Free accounts get 1 generation and Pro accounts 10 every 30 days ([src/lib/usage.ts](src/lib/usage.ts)).

## How it works

1. Sending a message starts an Inngest function, `code-agent/run`.
2. The function opens an E2B sandbox from the template in [sandbox-templates/nextjs](sandbox-templates/nextjs).
3. A GPT-4.1 coding agent, built with Inngest AgentKit, runs commands and reads and writes files in the sandbox, for up to 15 steps.
4. GPT-4o names the result and writes the reply. The preview URL, the files and the reply are saved with Prisma, and the project page shows them.

The agent lives in [src/inngest/functions.ts](src/inngest/functions.ts) and its instructions in [src/prompt.ts](src/prompt.ts).

## Stack

| Tool | Used for |
| --- | --- |
| Next.js 15 and React 19 | The app, with Turbopack in development |
| tRPC and TanStack Query | The type-safe API between the interface and the server |
| Inngest and AgentKit | The background job and the coding agent |
| OpenAI | GPT-4.1 writes the code, GPT-4o writes titles and replies |
| E2B | Cloud sandboxes that run each generated app |
| Clerk | Sign-in, plans and the pricing page |
| Prisma and PostgreSQL | Projects, messages, results and usage |
| shadcn/ui and Tailwind CSS 4 | The interface |

## Getting started

You need Node.js 20 or later, a PostgreSQL database, and accounts with OpenAI, E2B and Clerk.

```sh
git clone https://github.com/meharsulaiman/vibe.git
cd vibe
npm install
```

### 1. Configure the environment

Create a `.env` file in the project root. Prisma reads `.env`, so use it rather than `.env.local`.

```dotenv
DATABASE_URL=
NEXT_PUBLIC_APP_URL=http://localhost:3000

OPENAI_API_KEY=
E2B_API_KEY=

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
```

In Clerk, turn on billing and add a plan with the slug `pro` for the higher limit.

### 2. Build the sandbox template

The agent starts each sandbox from an E2B template. Build your own from the files in `sandbox-templates/nextjs`. The `e2b.toml` there belongs to my E2B team, so delete it first and the CLI creates a new template in yours.

```sh
npm i -g @e2b/cli
e2b auth login
cd sandbox-templates/nextjs
e2b template build --name your-template-name --cmd "/compile_page.sh"
```

Then put your template's name in `Sandbox.create(...)` in [src/inngest/functions.ts](src/inngest/functions.ts).

### 3. Set up the database

```sh
npx prisma migrate dev
```

### 4. Run it

Next.js and the Inngest dev server run side by side with [mprocs](https://github.com/pvolok/mprocs), as set up in [mprocs.yaml](mprocs.yaml):

```sh
npx mprocs
```

Or run `npm run dev` and `npx inngest-cli@latest dev` in two terminals.

Open [localhost:3000](http://localhost:3000), sign in and describe an app. The Inngest dev server at [localhost:8288](http://localhost:8288) shows each agent run step by step.

## Deployment

The demo runs on Vercel. In production, Inngest needs `INNGEST_EVENT_KEY` and `INNGEST_SIGNING_KEY` (the Inngest integration for Vercel adds them), and `NEXT_PUBLIC_APP_URL` should be your domain.
