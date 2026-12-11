# Operations

## Local Development

```bash
pnpm install
pnpm dev
```

Open `http://localhost:3000`.

## Useful Commands

```bash
pnpm dev            # Dev server with hot reload
pnpm build          # Production build
pnpm start          # Start production server
pnpm lint           # Comment ratchet, then ESLint
pnpm test           # Vitest suite, then the dead-code check
```

## Environment Variables

No environment variables are required. The app runs entirely with local data.

## CI

GitHub Actions runs `.github/workflows/ci.yml` on pushes and pull requests to `main`.
The workflow uses SHA-pinned actions and runs:

- `pnpm lint` (comment ratchet, then ESLint)
- `pnpm test`
- `pnpm build`

## Editing Quotes

Modify `data/quotes.json` directly. Each entry requires:

```json
{
  "id": 123,
  "quote": "Your quote text here",
  "author": "Author Name"
}
```

Ensure valid JSON after editing. Rebuild the application to pick up changes in production.

## Deployment

- Target platform: Vercel (zero-config).
- Also compatible with Netlify or any Node.js host.
- No environment variables needed for deployment.

## Package-manager maintenance

The `packageManager` field selects pnpm 11.29.1 by exact version and registry
SHA-512 integrity. This release includes upstream extraction, terminal-output
and bundled-dependency security fixes. Its authenticated artifact was qualified
before the seven-day observation window ends on December 17, 2026 at 19:51 UTC.
The dependency quarantine remains 10,080 minutes with the existing allowed
build scripts. CI derives the manager version from the same field.
[Upstream release](https://github.com/pnpm/pnpm/releases/tag/v11.29.1).
