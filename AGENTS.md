# Agent instructions

- This standalone Rust MCP follows the native Veoveo template/SDK/Core contracts. Read the crate's AGENTS.md and DESIGN.md.
- The design is in [crates/veoveo-mcp-embedding/DESIGN.md](crates/veoveo-mcp-embedding/DESIGN.md). Change it in the same change as the code.
- Work only in the assigned worktree; preserve concurrent work. The coordinator owns architecture and rollout, the builder owns full checks/builds/deployments. No subagents or model-provider calls during iteration.
- Pin dependencies to reviewed revisions. Keep the `contract` feature free of runtime/network/database dependencies.
- Generate embeddings only; no vector storage, search or pgvector here, and no compatibility migrations or extra orchestration. The `client` feature implements the SDK's `Embedder` so knowledge sources call this server.
- Use ready typed SDK routes, normal Hub registration/identity and native Core usage APIs. No handwritten MCP hosting or queries into Core tables.
- Never persist or log text, vectors, provider credentials or arbitrary upstream bodies. No automatic inference replay, redirects or CPU/FP16 fallback.
- Keep test logic in Rust; synthetic provider tests must be labelled synthetic. Docker can run the deterministic component checks with `docker build --target check .`. Choose checks and platforms to suit the task. Real GPU runtime qualification uses actual inference and is evaluated separately.
- The Dockerfile's `check` and `build` stages keep Cargo's registry, its Git checkouts and the workspace `target/` in BuildKit cache mounts, so consecutive checks reuse compiled crates. These caches live only in the build host's BuildKit, are built by the operator from our own repositories, and are never used by factory builds, which share no writable cache.
- Report platform-specific acceptance only from measured results, including real GPU inference where applicable. The user directs publication and rollout.
- Commit coherent reviewed changes without tool attribution. No GitHub creation or push before the coordinator's handoff.
