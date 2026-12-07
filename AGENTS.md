# AGENTS.md

## Package manager

- Vite+ (`vp`) is the single entry point; it drives pnpm underneath. Use `vp install`/`vp run <script>`; direct pnpm also works (`pnpm exec vp ...`) but `vp` is the documented front door.
- `shamefully-hoist=true` in `.npmrc` is required by Astro. Do not remove.

## Commands

| Command            | Does                                                  |
| ------------------ | ----------------------------------------------------- |
| `vp run dev`       | Start Astro dev server (port 4321)                    |
| `vp run build`     | Production build to `dist/`                           |
| `vp run preview`   | Preview the production build                          |
| `vp run lint`      | Lint with Oxlint through Vite+                        |
| `vp run typecheck` | Type-check TS (tsgolint) and `.astro` (`astro check`) |
| `vp run check`     | Lint + type-check in one command                      |
| `vp run format`    | Format with Oxfmt (opt-in; `check.fmt` is false)      |

There is no test suite and no CI. Verification: `vp run check` plus `vp run build` (a Docker build additionally proves deploy parity).

Note: `astro check` covers `.astro` templates; Vite+ (= Oxlint + tsgolint) only lints `<script>` blocks inside `.astro` files, so both are needed for full coverage.

## Dependencies

- Node `>=26.13.0`. The floor exists because Node released security patches in 26.13.0. Local tooling and the `ghcr.io/voidzero-dev/vite-plus:1.9.0` image run Node 26; Vite+ excludes Node 25.
- Vite+ is pinned in `devDependencies` (`vite-plus@1.9.0`); the global `vp` CLI delegates to it inside this project.
- `pnpm-workspace.yaml` (pnpm 12 reads overrides only there — `package.json#overrides` is ignored):
  - aliases `vite` to `@voidzero-dev/vite-plus-core@8.4.0`;
  - pins `vitest` to `5.1.2`, the version bundled with Vite+ 1.9.0, so any transitive Vitest matches the toolchain;
  - pins `@ungap/structured-clone` to `1.4.0` to patch CWE-502 (everything below `1.3.1` is the patched-away line). Do not remove this override.
  - pins `@emnapi/runtime` to `1.11.3`. Without it pnpm resolves the optional peer to `2.0.0-beta.2` tree-wide (`@napi-rs/wasm-runtime` declares `^1.7.1 || ^2.0.0-alpha.4`, which accepts the beta), which breaks `import('@astrojs/check')` with `this.bridge.setLastError is not a function` and crashes `astro check` at process exit. All consumers' declared ranges accept `^1.7.1`.
  - pins `unifont>undici` to `^8.12.2`. unifont declares `undici: ^8.0.0`, but a stale lockfile resolution kept `undici@8.11.2`, which carries four high-severity advisories (GHSA-xjj6-f33q-929c, GHSA-4w7w-5xrc-9h26, GHSA-2m5v-pch6-74hx, GHSA-qrxm-fqhp-jwvm). The scoped selector leaves the shadcn chain's `undici@7.x` untouched.
  - pins `cross-spawn` to `7.1.2`, `fast-uri` to `3.1.9`, `ip-address` to `10.7.7`, and `systeminformation` to `5.33.32` to patch advisories in the dev-only `shadcn` and `@astrojs/check` chains.
  - Keep the `vite` alias in step with the Vite version Astro requires. Astro 7.4 needs `vite ^8.4.0`, so core 8.4.0 resolves cleanly; a mismatch brings back pnpm's "unmet peer vite" warning.
- `tsconfig.json` has no `baseUrl`: tsgolint (TypeScript 7) rejects it. The `#/*` → `./src/*` paths alias works without it.
- `typescript` stays at `6.0.3`: `astro check` hard-blocks TypeScript 7.0 ("does not currently support TypeScript 7.0"), and the experimental replacement `@astrojs/ts-content-mapper` targets 7.1+. Revisit when Astro ships TS 7.1 support.
- `sharp` must stay a direct dependency: Astro 7 declares it as an _optional peer_, which pnpm never auto-installs. Removing it breaks fresh installs (Docker builds) with `Could not find Sharp` — local builds can still pass because image generation reuses the cache, hiding the breakage.

## Icons — two systems

- Footer uses `@lucide/astro` components. There is no React anywhere; the React stack (@astrojs/react, react, react-dom) was removed — don't reintroduce it.
- Link icons in `Links.astro`/`Link.astro` are Font Awesome classes (`fa-*`) on `<i>` tags, with a `fa-shake` hover animation added by the inline script in `Link.astro`. Brand icons (GitHub, Bluesky, …) don't exist in lucide — don't convert them.

## shadcn/ui

- Managed by the `shadcn` CLI (`pnpm exec shadcn add <name>`; config in `components.json`). Theme lives in `src/styles/globals.css`; helpers in `src/lib/utils.ts` (`cn()`) and `src/lib/button-variants.ts`.
- `tsconfig.json` is load-bearing: the `#/*` → `./src/*` alias is used by imports and resolved by Astro/Vite at build time. Breaking it breaks the build.

## Project structure

- `src/pages/` — routes (file-based routing)
- `src/components/` — Link, Links, Header, Footer
- `src/layouts/` — Layout wrapper
- `src/styles/globals.css` — Tailwind + shadcn theme variables
- `public/` — static assets (favicons); `src/images/` — images optimized by Astro

## Docker / deployment

- Root `Dockerfile`: multi-stage production build (`ghcr.io/voidzero-dev/vite-plus:1.9.0` running `vp install --frozen-lockfile`, `vp run check`, `vp run build` → alpine + Caddy file-server on port 80).
- The Vite+ image runs as non-root `vp:vp`; `WORKDIR` creates `/app` owned by that user, and `COPY --chown=vp:vp` keeps copied files writable by it.
- Deploys via Dokploy: clone of `main` + `docker build` — keep `main` buildable; build failures show up only on the next deploy.
