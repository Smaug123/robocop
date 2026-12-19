# Working on robocop

Put shared review logic in `robocop-core`. Check both `robocop-cli` and `robocop-server` when changing its API.

Read [CLAUDE.md](CLAUDE.md) for the project conventions and detailed commands.

Run these checks from the repository root.

```sh
nix develop -c cargo test
nix develop -c cargo clippy
```
