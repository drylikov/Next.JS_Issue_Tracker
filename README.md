# Next.js issue tracker


<a href="https://github.com/drylikov/NextGram/actions/workflows/ci.yml"><img src="https://github.com/drylikov/NextGram/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)](https://www.prisma.io)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)


> Next.js & TypeScript issue tracker visualizing GitHub issue and PR history over time with Prisma and visx.


## Tech Stack

- **Framework:** Next.js 12 & React 18
- **Language:** TypeScript (strict mode)
- **Database & ORM:** MySQL with Prisma 4
- **Charts:** visx, D3, and date-fns
- **Styling:** Tailwind CSS

## Getting Started

```bash
pnpm install
```

Set the required `DATABASE_URL` environment variable pointing to your MySQL database, then run:

```bash
pnpm exec prisma generate
pnpm dev
```

## Scripts

```bash
pnpm dev        # Start local development server
pnpm build      # Generate Prisma Data Proxy client and build for production
pnpm start      # Start production server
pnpm lint       # Run Next.js ESLint checks
pnpm typecheck  # Run TypeScript compiler checks
```

## Idea

This project was inspired by [VS Code Issue Tracker](https://vscode.rocks/vscode-issue-tracker).


## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
