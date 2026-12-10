# Laravel V

A Laravel-inspired full-stack web framework for the [V programming language](https://vlang.io) — familiar structure, explicit container, no globals. Modeled on the official [Laravel Go](https://github.com/laravel/go) framework (`laravel/go` + `laravel/go-framework`).

**Landing page: <https://laravelv.github.io> · Docs: <https://laravelv.github.io/docs>**

```sh
curl -fsSL https://raw.githubusercontent.com/laravelv/skeleton/main/installer.vsh -o installer.vsh
v run installer.vsh my-app
cd my-app && v run .
```

Then open `http://localhost:8080` — run the suite with `v test tests/`.

Apps import the framework as `import laravelv.laravel`; VPM installs it (and its package dependencies) with `v install laravelv.laravel`.

## Start here

- 📖 **Docs site: <https://laravelv.github.io/docs>** — installation, lifecycle, routing, ORM, queues, auth, Inertia, testing, and the Laravel Go parity checklist.
- 🚀 [laravelv/skeleton](https://github.com/laravelv/skeleton) — the application skeleton (`bootstrap/`, `routes/`, `handlers/`, `models/`, `providers/`, `commands/`).
- 🧩 [laravelv/laravel](https://github.com/laravelv/laravel) — the reusable `laravel` module (`import laravelv.laravel`: container, router, ORM, validation, cache, auth, queues, …), installed at `.vmodules/laravelv/laravel`.
- 📊 [laravelv/benchmark](https://github.com/laravelv/benchmark) — continuous Laravel V vs Laravel Go load benchmarks, same route, same load, same machine.

## Packages

One repo per concern, extracted from the skeleton and versioned independently:

| Repo | Import | What it is |
| ---- | ------ | ---------- |
| [laravelv/validation](https://github.com/laravelv/validation) | `import laravelv.validation` | Pipe-rule validation engine + custom-rule registry |
| [laravelv/cache](https://github.com/laravelv/cache) | `import laravelv.cache` | Memory, file, and tagged cache stores |
| [laravelv/session](https://github.com/laravelv/session) | `import laravelv.session` | Session store |
| [laravelv/filesystem](https://github.com/laravelv/filesystem) | `import laravelv.filesystem` | Local-disk filesystem abstraction |
| [laravelv/mail](https://github.com/laravelv/mail) | `import laravelv.mail` | Mailables with log and SMTP drivers |
| [laravelv/broadcasting](https://github.com/laravelv/broadcasting) | `import laravelv.broadcasting` | WebSocket broadcasting with channel authorization |
| [laravelv/workflows](https://github.com/laravelv/workflows) | `import laravelv.workflows` | Durable, checkpointed multi-step workflows |
| [laravelv/fuse](https://github.com/laravelv/fuse) | `import laravelv.fuse` | Circuit breaker for queue jobs (failure windows, probe recovery, classifiers) |
| [laravelv/docs](https://github.com/laravelv/docs) | — (this site) | Docs site source (VitePress, GitHub Pages) |

## Layout convention

Every Laravel V app maps 1:1 to Laravel Go: `main.v`, `bootstrap/app.v`
(`options()`), `routes/web|api|channels.v`, `handlers/<res>/`,
top-level `models/` and `providers/`, `jobs/`, `events/`, `listeners/`,
`commands/`, `services/`, `database/{migrations,seeders,factories}`,
`tests/feature/`. Pinned toolchain: stock V 0.5.3.

## License

MIT — see [LICENSE](https://github.com/laravelv/.github/blob/main/LICENSE).
