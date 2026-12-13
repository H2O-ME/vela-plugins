# vela-plugins

Vela 官方插件市场示例仓库。与 ZCode / Claude 插件生态**同格式**：

- 市场清单：`.claude-plugin/marketplace.json`（兼容根目录 `marketplace.json` fallback）
- 插件清单：`plugins/<name>/.claude-plugin/plugin.json`（ZCode 的 `.zcode-plugin/plugin.json` 优先级更高，三端通吃）

在 Vela 中添加：插件市场 → 添加市场源，输入 `H2O-ME/vela-plugins`，
即可浏览并安装 `vela-hello` 示例插件（技能 + 斜杠命令 + 子智能体）。

zelfde marketplace.json 也可加进 ZCode，两边互认，不需要为任一端改格式。
