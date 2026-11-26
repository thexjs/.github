# x

A full-stack React framework built **natively on Bun** — `Bun.serve()` and Bun's own bundler are the dev server and build tool, no separate bundler process negotiating with a separate server runtime. Astro-style static-first frontend with opt-in islands, Next.js-style backend (file-based routing, API routes, server functions, SSR/SSG/ISR), security hardened by default (CSP, CSRF, rate limiting, env-isolation scanning), with a real typed data layer underneath.

```bash
bun create thexjs-app@latest my-app
```

## Where to go

- **[thexjs/x](https://github.com/thexjs/x)** — the framework: core runtime, CLI, auth, env validation, adapters, and the scaffolder.
- **[Docs](https://thexjs.abdelkabir.me/)** — guides, API reference, deployment.
- **[Discussions](https://github.com/thexjs/x/discussions)** — questions, ideas, and the project's roadmap conversation.
- **[Roadmap & API stability matrix](https://github.com/thexjs/x/blob/main/ROADMAP.md)** — what you can rely on today vs. what's still moving.

## This is a one-maintainer project, and we're looking for a second

`x` has a solid security/testing/CI posture for a project this young, but the single biggest risk to anyone depending on it is availability, not code quality — there's one person with merge rights. If you've been contributing, using `x` in production, or just want to get more involved, [the open co-maintainer discussion](https://github.com/thexjs/x/discussions/356) is the place to raise your hand. See [`GOVERNANCE.md`](https://github.com/thexjs/x/blob/main/GOVERNANCE.md) for how scoped maintainer access actually grows.
