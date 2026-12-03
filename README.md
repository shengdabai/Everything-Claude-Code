# Everything Claude Code

A collection of Claude Code agents, skills, commands, rules, hooks, and MCP configuration examples. Start by browsing individual files. Reading the examples does not require Claude Code, a plugin install, or a model call.

## Start here

| What you want to inspect | Repository entry |
| --- | --- |
| Plugin name, local source, and registration | [Marketplace manifest](.claude-plugin/marketplace.json) and [plugin manifest](.claude-plugin/plugin.json) |
| Agent prompts and reusable workflows | [Agents](agents/), [skills](skills/), and [commands](commands/) |
| Behavioral rules and working context | [Rules](rules/), [contexts](contexts/), and [examples](examples/) |
| Commands that can run on Claude Code events | [Hook definitions](hooks/hooks.json) and [hook scripts](scripts/hooks/) |
| Optional external tool configurations | [MCP examples](mcp-configs/) |

For example, open a file under `skills/` and read its frontmatter and instructions before deciding whether to use it. The manifests describe the local collection. They do not prove that the plugin is installed, that a public marketplace listing is available, or that its components run in your Claude Code version. The [marketplace guide](plugins/README.md) explains general plugin concepts and also mentions unrelated plugins.

Do not copy the whole configuration into an active profile for a first look. Inspect hook commands and MCP destinations separately, then enable only what you need in a dedicated test profile. Never put real credentials in examples.

## Local checks

The repository has no npm package to install. With Node.js available, you can check the two manifests from the repository root:

```bash
node -e 'const fs=require("node:fs"); for (const p of [".claude-plugin/marketplace.json",".claude-plugin/plugin.json"]) JSON.parse(fs.readFileSync(p,"utf8"))'
```

The [test runner](tests/run-all.js) runs three Node.js suites for utility functions, package-manager selection, and hooks. Run `node tests/run-all.js` only in an isolated test account or container. Hook tests can write a session fixture and a compaction log beneath the Node process’s home directory. Review all three suite summaries, not just the final exit code. These tests do not install a plugin, connect an MCP server, or verify a live Claude Code session.

## 中文速览

先读上表中的单个代理、技能或命令，再决定是否启用。想看插件声明时，先看两个 manifest。想看自动执行行为时，先看 Hook 定义，再看它调用的脚本。不要把整套示例复制到日常配置。只看内容不需要安装，运行 Hook 测试要用隔离环境。

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution and original author details, [SECURITY.md](SECURITY.md) for reporting, and [MIT LICENSE](LICENSE) for license terms. This repository is maintained by [Tony Sheng](https://github.com/shengdabai).
