# Contributing to douyin-cli

欢迎提供可复现的 CLI、OpenAPI、协议解析、媒体处理和 MCP 改进。保留官方 OAuth 和网页凭据的各自用途、结构化错误以及明确的功能边界。

## Local verification

Use the toolchain declared in rust-toolchain.toml and the locked dependencies. The README documents the local offline checks:

```sh
cargo fmt --check
cargo test --locked --offline
cargo clippy --locked --offline --all-targets -- -D warnings
```

For changes to the phone bridge use `node tools/test-phone-agent.mjs`, which exercises synthetic/local fixtures. Build release artifacts or validate actual Android devices only when separately needed and authorized. Keep the existing repository issue template as the reporting entry.

## Review evidence

Report OS, CLI version/commit, exact command with account and private IDs replaced by placeholders, expected structured result/error and reproducible fixture. Use synthetic or legitimately redistributable media and fake tokens/endpoints. Do not log or commit cookies, OAuth keys, device tickets, IM credentials, private messages, or streams. Do not perform real login/post/comment/live actions, collect unrelated user data, or bypass platform verification solely for tests. Rate limits, authentication failures, unavailable fields and unsupported behavior should remain accurately represented.


## Contribution workflow

Search existing issues and PRs, then create one focused branch from the default branch. Use the account's shared issue/PR templates or any repository-specific template. Explain the problem, actual tests and remaining limitations; keep unrelated changes out. Sensitive security reports belong in a private vulnerability channel if enabled or a private maintainer contact.

Contributions must be yours to submit and compatible with the existing AGPL-3.0 repository license. Preserve applicable notices. Human and AI-assisted contributions use the same evidence and review standard.
