# clawdbot-model-config

远程配置Clawdbot使用第三方中转模型。SSH连接到服务器，修改配置文件，重启服务。

## 使用场景

- 用户说"配置clawdbot模型"、"修改clawdbot中转"、"设置clawdbot API"时触发
- 需要将clawdbot切换到第三方API中转服务时使用

## 配置参数

使用前请填写以下信息：

```yaml
# SSH连接信息
ssh_host: ""          # 服务器IP，如 118.196.17.31
ssh_user: "root"      # SSH用户名，默认root
ssh_password: ""      # SSH密码（如已配置免密登录可留空）
ssh_port: 22          # SSH端口，默认22

# API中转配置
provider_name: ""     # Provider名称，如 580ai
base_url: ""          # API地址，如 https://cc.580ai.net
api_key: ""           # API密钥
api_type: "anthropic-messages"  # API类型

# 模型配置
model_id: "claude-opus-4-5-20251101"
model_name: "Claude Opus 4.5"
context_window: 200000
max_tokens: 8192
```

## 执行流程

### 1. SSH连接到服务器

```bash
ssh -o StrictHostKeyChecking=no -p {{ssh_port}} {{ssh_user}}@{{ssh_host}}
```

如需设置免密登录：
```bash
# 本地生成密钥（如果没有）
ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa

# 复制公钥到服务器
cat ~/.ssh/id_rsa.pub | ssh {{ssh_user}}@{{ssh_host}} "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

### 2. 查看当前配置

```bash
ssh {{ssh_user}}@{{ssh_host}} "cat /root/.clawdbot/clawdbot.json"
```

### 3. 修改配置文件

配置文件路径：`/root/.clawdbot/clawdbot.json`

需要添加/修改的JSON结构：

```json
{
  "models": {
    "mode": "merge",
    "providers": {
      "{{provider_name}}": {
        "baseUrl": "{{base_url}}",
        "apiKey": "{{api_key}}",
        "api": "{{api_type}}",
        "models": [
          {
            "id": "{{model_id}}",
            "name": "{{model_name}}",
            "reasoning": false,
            "input": ["text", "image"],
            "cost": {
              "input": 0,
              "output": 0,
              "cacheRead": 0,
              "cacheWrite": 0
            },
            "contextWindow": {{context_window}},
            "maxTokens": {{max_tokens}}
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "{{provider_name}}/{{model_id}}"
      },
      "models": {
        "{{provider_name}}/{{model_id}}": {}
      }
    }
  }
}
```

### 4. 更新配置的命令示例

使用sed替换apiKey（适用于更新已有配置）：
```bash
ssh {{ssh_user}}@{{ssh_host}} "sed -i 's/旧apiKey/新apiKey/g' /root/.clawdbot/clawdbot.json"
```

或直接写入整个配置：
```bash
echo '完整JSON内容' | ssh {{ssh_user}}@{{ssh_host}} "cat > /root/.clawdbot/clawdbot.json"
```

### 5. 重启服务

```bash
ssh {{ssh_user}}@{{ssh_host}} "clawdbot gateway restart"
```

### 6. 验证状态

```bash
ssh {{ssh_user}}@{{ssh_host}} "clawdbot gateway status"
```

## 完整配置文件示例

```json
{
  "meta": {
    "lastTouchedVersion": "2026.1.24-3",
    "lastTouchedAt": "2026-01-30T11:18:32.656Z"
  },
  "models": {
    "mode": "merge",
    "providers": {
      "580ai": {
        "baseUrl": "https://cc.580ai.net",
        "apiKey": "your-api-key-here",
        "api": "anthropic-messages",
        "models": [
          {
            "id": "claude-opus-4-5-20251101",
            "name": "Claude Opus 4.5",
            "reasoning": false,
            "input": ["text", "image"],
            "cost": {
              "input": 0,
              "output": 0,
              "cacheRead": 0,
              "cacheWrite": 0
            },
            "contextWindow": 200000,
            "maxTokens": 8192
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "580ai/claude-opus-4-5-20251101"
      },
      "models": {
        "580ai/claude-opus-4-5-20251101": {}
      },
      "workspace": "/root/clawd",
      "compaction": {
        "mode": "safeguard"
      },
      "maxConcurrent": 4,
      "subagents": {
        "maxConcurrent": 8
      }
    }
  },
  "messages": {
    "ackReactionScope": "group-mentions"
  },
  "commands": {
    "native": "auto",
    "nativeSkills": "auto"
  },
  "channels": {
    "feishu": {
      "appId": "your-app-id",
      "appSecret": "your-app-secret"
    }
  },
  "gateway": {
    "port": 18789,
    "mode": "local",
    "bind": "loopback",
    "auth": {
      "mode": "token",
      "token": "your-gateway-token"
    }
  },
  "plugins": {
    "entries": {
      "feishu": {
        "enabled": true
      }
    }
  }
}
```

## 常见问题

### SSH连接需要密码
设置免密登录（见流程第1步），或使用sshpass：
```bash
sshpass -p "密码" ssh user@host "命令"
```

### 配置文件JSON语法错误
检查是否有非法字符（如Windows路径的`\`），使用在线JSON验证工具检查。

### 重启后服务不可用
```bash
# 查看日志
ssh {{ssh_user}}@{{ssh_host}} "tail -50 /tmp/clawdbot/clawdbot-$(date +%Y-%m-%d).log"

# 检查状态
ssh {{ssh_user}}@{{ssh_host}} "clawdbot gateway status"
```
