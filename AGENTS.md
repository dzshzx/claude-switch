# claude-switch 开发指南

本仓为公开仓库（默认分支 `master`）：提交说明、文档、注释与测试只能使用模拟数据，不得出现本机路径、私有域名、主机名、真实邮箱或令牌。gitleaks 扫描命中测试假值时，按值登记到 `.gitleaks-test-values.toml`。

- **合入前检查**：`bash scripts/check.sh`；开发期间单独跑测试用 `go test -count=1 ./...`。`scripts/gatelib.sh` 与 `scripts/format.sh` 由 `gate-sync` 统一分发，不在本仓单独修改；启用的格式化工具配置在 `scripts/format.conf`。
- **向后兼容**：导出包 `account`、`--json` 输出字段（由 `TestJSONFieldNames` 测试锁定）、退出码、标准错误前缀 `claude-switch: ` 及「还有 Claude Code 进程在跑」「没有叫」两句提示，以及 `~/.local/state/claude-switch/` 的存档格式均须保持向后兼容。
- **依赖**：仅使用 Go 标准库；新增第三方依赖前须先登记到 `go-deps-allowlist.txt`。
