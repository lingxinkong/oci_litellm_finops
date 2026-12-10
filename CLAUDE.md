# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Read [AGENTS.md](AGENTS.md) for repository rules and any scoped `AGENTS.md` before editing. For translation or pricing work, read the live QA requirements in the root file before changing code. The upstream contribution workflow is in [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md). The [README](README.md) has SDK and proxy examples and links to the separate public documentation repository.

## Development commands

Run from the repository root unless noted. Dependencies are managed with `uv` and `uv.lock`. Editable installs and package builds use Maturin to compile the PyO3 extension, so they require the Rust toolchain declared in `litellm/rust/rust-toolchain.toml`. Use a POSIX shell for Make targets that invoke shell scripts.

| Task | Command |
| --- | --- |
| Install SDK development dependencies | `make install-dev` (or `uv sync --inexact --frozen`) |
| Set up the proxy, dashboard, and E2E dependencies | `make bootstrap` (also generates the Prisma client) |
| Install all test extras for broader proxy or database tests | `make install-test-deps` |
| Build the main Python wheel and sdist | `uv build` |
| Build the separate SDK-only distribution | `python litellm/scripts/build_core_distribution.py --out-dir dist/core` (install in a separate environment because both distributions provide `import litellm`) |
| Format Python or check formatting | `make format` or `make format-check` |
| Check the current change | `make check` (staged files if any, otherwise the diff against the default branch's merge base) |
| Run the full lint target | `make lint` (Ruff, basedpyright, rule-count gates, and import checks) |
| Lint the Rust workspace or test the built extension | `make lint-rust-clippy` or `make test-rust-extension` |
| Run one unit test | `uv run --no-sync pytest tests/unit/litellm_core_utils/test_get_llm_provider_logic.py::test_get_llm_provider -v` |
| Run unit tests at suite scale | `make test-unit` or a narrower `make test-unit-*` target listed by `make help` |

For local developer mode, put service settings in the root `.env`. Start the database and metrics services with `docker compose -f litellm/deploy/compose/docker-compose.yml up db prometheus`, then start the bootstrapped backend with `uv run --no-sync python litellm/proxy/proxy_cli.py --config litellm/proxy/dev_config.yaml`. For before-and-after proxy QA, use the worker and Redis setup in the root `AGENTS.md`.

From `litellm/ui/litellm-dashboard`, run `npm run dev`, `npm run build`, or `npm run typecheck`. Run focused dashboard tests with `npx vitest run path/to/file.test.tsx`. For backend route or schema changes, follow the dashboard's [AGENTS.md](litellm/ui/litellm-dashboard/AGENTS.md) and regenerate its OpenAPI types with `npm run gen:api` rather than editing `src/lib/http/schema.d.ts`.

### Pick the test tier

[Unit tests](tests/unit/AGENTS.md) run in process and mirror `litellm/`. Start with the matching file. If you add a directory, verify CI shard coverage with `uv run --no-sync pytest tests/unit/test_assert_ci_coverage.py`.

[Integration tests](tests/integration/README.md) exercise real I/O with an owned, scripted upstream. The gateway suites use a real proxy, PostgreSQL, and Redis. After setting up the isolated services described there, use `uv run --no-sync python tests/integration/run.py providers` for the provider group, or append a file or pytest node ID from that group to narrow the run.

[Live E2E tests](tests/e2e/CONTRIBUTING.md) exercise the deployed proxy and real providers where applicable. After configuring the proxy URL and credentials, select a suite with `uv run --group e2e-dev pytest tests/e2e/llm_translation/ -v`. Tests of the E2E harness itself live in `tests/e2e_harness/` and run without a proxy.

## Architecture

**SDK and provider translation.** The public `litellm` package exposes direct SDK calls, with Chat Completions in `litellm/main.py` and other surfaces such as Responses in their own packages. Provider resolution starts at `litellm/litellm_core_utils/get_llm_provider_logic.py`. Trace from the requested surface to the matching adapter under `litellm/llms/`, often a `transformation.py` paired with `llms/custom_httpx/llm_http_handler.py`. Native adapters and cross-surface bridges can take different paths for the same provider. For shared message-format handling, check `litellm/litellm_core_utils/prompt_templates/factory.py` first.

**Proxy and routing.** `litellm/proxy/proxy_cli.py` launches the FastAPI app in `proxy_server.py`. Inference routes typically authenticate through `proxy/auth/`, then use `ProxyBaseLLMRequestProcessing` in `common_request_processing.py` for shared request processing and hooks. `route_llm_request.py` dispatches to the Router or directly to the SDK, depending on the operation and deployment. `model_list` maps public model groups to deployments through `litellm_params`. `litellm/router.py` exposes the Router facade used by both the proxy and SDK callers. The Rust `router-core` crate owns the deployment registry, selection, retries, fallbacks, and cooldowns. `litellm/router_rust/core.py` connects it to the Python host, which invokes the SDK for the selected deployment.

**Pricing and gateway state.** The SDK and proxy share the pricing path from `litellm_core_utils/litellm_logging.py` to `litellm/cost/entry.py`. Read [the cost path trace](litellm/cost/README.md) for Rust pricing and Python fallback boundaries. Model prices, limits, and capabilities come from `model_prices_and_context_window.json` and its bundled mirror `litellm/model_prices_and_context_window_backup.json`. The Rust bridge embeds the root map at build time. The proxy tracks spend through `proxy/hooks/proxy_track_cost_callback.py` and `proxy/spend_tracking/`. PostgreSQL stores durable gateway state and spend logs, while Redis can share counters and routing state across workers. The proxy schema is in `litellm/proxy/schema.prisma`, and versioned Prisma migrations are in `litellm/proxy-extras/litellm_proxy_extras/migrations/`.

**Rust gateway and dashboard.** The Rust SDK bridge and the Rust front door are separate. With `LITELLM_RUST_FIRST` enabled, a supervisor places Rust on the public port to serve eligible requests and forwards the rest to Python. Keep forwarding decisions in [proxy/rust_forward/](litellm/proxy/rust_forward/AGENTS.md), outside Python route handlers. The Next.js dashboard is a client of the proxy's management API. It runs separately in development and the proxy can serve its bundled static build under `/ui`.
