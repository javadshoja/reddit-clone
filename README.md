# Reddit Clone

A community-style web application built with Next.js and a PostgreSQL-backed data layer.

## Technology stack

- **Framework:** [Next.js](https://nextjs.org/) (App Router)
- **Language:** TypeScript
- **Database:** [Neon](https://neon.tech/) (serverless PostgreSQL)
- **ORM:** [Drizzle ORM](https://orm.drizzle.team/)
- **Authentication:** [Auth.js](https://authjs.dev/)
- **UI:** [shadcn/ui](https://ui.shadcn.com/), Tailwind CSS, and Radix UI
- **File uploads:** [UploadThing](https://uploadthing.com/)
- **Caching / Redis:** [Upstash](https://upstash.com/)

## Getting started

### Prerequisites

- Node.js
- A package manager (npm or pnpm)
- The external services and environment variables required by the application

### Install dependencies

```bash
npm install
```

### Configure environment

Create a local environment file based on the variables used by the application, and provide the required credentials for the database, authentication, file uploads, and Redis.

Do not commit real credentials or API keys.

### Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Useful scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build the application |
| `npm start` | Start the production server |
| `npm run db:push` | Push the Drizzle schema to the configured database |

## Project status

This repository is a personal project. Review the dependency versions and service configuration before using it as a production application.

## License

See the repository's license file, if present.
