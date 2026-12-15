# tmpl-javascript-pnpm-react

KubeRocketCI template for a single-page web app built with React 19, TypeScript and Vite, served by nginx.

## Stack

| Component       | Version                                            |
| --------------- | -------------------------------------------------- |
| Node.js (build) | 24 LTS                                             |
| React           | 19                                                 |
| TypeScript      | 6                                                  |
| Vite            | 8                                                  |
| Package manager | pnpm 11                                            |
| Tests           | Vitest, Testing Library, V8 coverage               |
| Runtime image   | `nginxinc/nginx-unprivileged:1.31-alpine3.23-slim` |

## Scripts

```bash
pnpm install --frozen-lockfile                 # install dependencies
pnpm run dev             # dev server with HMR
pnpm run build           # type-check and build to dist/
pnpm run type-check      # tsc
pnpm run lint            # ESLint
pnpm run format:check    # Prettier
pnpm test                # run the tests
pnpm run test:coverage   # tests with coverage
```

## Docker

The Dockerfile copies the built `dist/`, so build first. nginx listens on port 8080.

```bash
pnpm install --frozen-lockfile && pnpm run build
docker build -t tmpl-javascript-pnpm-react .
docker run --rm -p 8080:8080 tmpl-javascript-pnpm-react
```

## License

Apache License 2.0, see [LICENSE](LICENSE).
