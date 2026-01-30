# Clawdbot Model Config Skill

一个用于远程配置 [Clawdbot](https://github.com/clawdbot/clawdbot) 使用第三方API中转模型的 Claude Code Skill。

## 功能

- SSH连接到远程服务器
- 配置Clawdbot使用第三方API中转（如580ai等）
- 设置自定义模型（Claude、GPT等）
- 一键重启服务

## 安装

将此仓库克隆到你的 Claude Code skills 目录：

```bash
git clone https://github.com/AD207warlord/clawdbot-model-config.git
```

或者直接复制 `SKILL.md` 到你的 skills 文件夹。

## 使用

在 Claude Code 中说：
- "配置clawdbot模型"
- "修改clawdbot中转"
- "设置clawdbot API"

## 配置参数

| 参数 | 说明 | 示例 |
|------|------|------|
| `ssh_host` | 服务器IP | `118.196.17.31` |
| `ssh_user` | SSH用户名 | `root` |
| `ssh_password` | SSH密码 | （如已配置免密可留空） |
| `ssh_port` | SSH端口 | `22` |
| `provider_name` | Provider名称 | `580ai` |
| `base_url` | API地址 | `https://cc.580ai.net` |
| `api_key` | API密钥 | `sk-xxx` |
| `model_id` | 模型ID | `claude-opus-4-5-20251101` |

## License

MIT
