# claude-switch

在一台 Linux 机器上给 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 冷切换多个 claude.ai 账号，或者切到一个不登录账号、改用一份设置文件的「非账号目标」（比如经 API 网关用 API Key）。非官方工具，与 Anthropic 无关。

源码已迁到 [Zeta](https://github.com/dzshzx/Zeta) 仓的 [`cmd/claude-switch`](https://github.com/dzshzx/Zeta/tree/master/cmd/claude-switch)（按 Apache License 2.0 授权），以后的开发与更新都在那边。现在这样装：

```sh
go install github.com/dzshzx/Zeta/cmd/claude-switch@latest
```

完整说明见那边的 README。本仓只保留 v0.0.6 及更早版本的 tag 与 Release 供查阅，不再出新版。

## English

claude-switch cold-switches [Claude Code](https://docs.anthropic.com/en/docs/claude-code) on one Linux machine between several claude.ai accounts, or to a "settings target" that does not log in to claude.ai and uses a Claude Code settings file instead (for example an API gateway with an API key). It is an unofficial tool, not affiliated with or endorsed by Anthropic.

The source has moved to [`cmd/claude-switch`](https://github.com/dzshzx/Zeta/tree/master/cmd/claude-switch) in the [Zeta](https://github.com/dzshzx/Zeta) repository (licensed under Apache License 2.0), where all further development happens. Install it with:

```sh
go install github.com/dzshzx/Zeta/cmd/claude-switch@latest
```

See the README there for full documentation. This repository only keeps the tags and Releases of v0.0.6 and earlier for reference; no new versions will be published here.
