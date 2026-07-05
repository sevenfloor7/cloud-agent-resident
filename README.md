# cloud-agent-resident

**在云服务器上运行 Claude Code / Codex，并让它常驻。**

一份面向零基础用户的完整指南（也可作为 Claude 的 skill 使用）：从买一台云服务器开始，到 SSH 登录、安装 CLI、tmux 常驻、免确认模式，再到把旧的聊天记录和记忆搬进来、接上 MCP 工具。

- 支持 **Claude Code** 和 **Codex**，公共步骤统一，仅在安装与登录处分岔
- 覆盖 **腾讯云 / 阿里云 / Vultr / AWS Lightsail** 四家云厂商的差异点
- 所有命令经过实机验证，常见坑位（用户名、Cloudflare 拦截、OOM 假死、tmux 崩溃、登录过期）均有对照解法

全部内容见 [SKILL.md](./SKILL.md)。

> 遇到任何报错：把报错原文完整复制，扔给你的 Claude / Codex。他多半比任何教程更快帮你解决。
