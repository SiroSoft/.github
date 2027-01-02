# SiroSoft

**SiroPHP** is an AI-native, small and fast PHP API framework — a core with
**zero runtime Composer dependencies**, production trace + side-effect-aware
replay debugging, and an MCP server so AI coding agents work through
approval-gated tools. It already runs real products: an e-commerce platform
and an ERP.

```bash
composer create-project sirosoft/api my-app
```

Requires PHP 8.4.1+. Docs and benchmarks: **https://sirophp.com**

Current versions (1 Jan 2027): core v1.6.8 · skeleton v1.2.5 · MCP v0.4.6 · installer v1.0.21.

## The ecosystem

| Project | What it is |
|---|---|
| [SiroPHP](https://github.com/SiroSoft/SiroPHP) | Application skeleton — start here. Pulls exactly 1 Composer package; new apps ship `AGENTS.md` / `CLAUDE.md` / `llms.txt` for AI agents. |
| [siro-core](https://github.com/SiroSoft/siro-core) | The framework core: routing, ORM, JWT auth, validation, queue, mail, trace/replay. 0 runtime dependencies (measured 9 Dec 2026). |
| [siro-mcp-server](https://github.com/SiroSoft/siro-mcp-server) | MCP server for AI agents: 9 tools, 4 resources, 35-command CLI whitelist, human approval for code generators. |
| [siro-admin-next](https://github.com/SiroSoft/siro-admin-next) | Next.js admin interface on the same API/auth contract. |
| [siro-admin-nuxt](https://github.com/SiroSoft/siro-admin-nuxt) | Nuxt admin interface on the same API/auth contract. |
| [SiroCommerce-Community](https://github.com/SiroSoft/SiroCommerce-Community) | Open-source e-commerce platform built on SiroPHP — storefront, admin, catalog, orders, plugins. Live demo: https://demo.sirocommerce.sirosoft.net |

## Built with SiroPHP

- **SiroCommerce** — e-commerce platform (Community edition is open source).
  Live storefront demo: https://demo.sirocommerce.sirosoft.net (14 themes — 9 Free + 5 Pro; product landing: https://sirocommerce.sirosoft.net)
- **SiroERP-Lite** — a working ERP (products, orders, inventory, tax,
  reporting) running on the same stack. Live demo: https://erp-lite.sirosoft.net

## Measured, not marketed

Numbers we publish come with a method, a date, and caveats. Example: on a
1-CPU small-hosting benchmark (Dec 2026, mixed CRUD/auth/login workload)
SiroPHP measured **81.2 req/s, #4 of 6** PHP frameworks tested — behind Slim,
Symfony and API Platform, ahead of Yii3 and Laravel — with the second-lowest
memory use and a 6.1 MiB vendor directory from a single package. Method and
raw logs live in [siro-core/BENCHMARK.md](https://github.com/SiroSoft/siro-core/blob/main/BENCHMARK.md).

Known limits, stated plainly: the in-core `Ai/` module is **experimental**
(Gemini/Anthropic integrations are not live-verified yet), and no independent
penetration test has been run recently.

## Community

Questions, feedback and "I tried to install it and got stuck" reports are
welcome in [Discussions](https://github.com/SiroSoft/SiroPHP/discussions) —
especially the stuck reports. They are how the install path gets better.

Contact: [founder@sirophp.com](mailto:founder@sirophp.com)
