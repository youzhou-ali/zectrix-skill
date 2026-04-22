# Zectrix Device Skill

[English](#english) | [中文](#中文)

---

## 中文

### 简介

`zectrix-device` 是一个 [Claude Code](https://claude.com/claude-code) Skill，用于通过极趣云平台 Open API 管理 IoT 设备。

### 功能

- **设备管理** — 查询已绑定的设备列表
- **待办事项** — 增删改查、标记完成/取消完成
- **显示推送** — 推送图片、文本、标题+正文到墨水屏设备
- **页面管理** — 删除指定页面或清空全部页面

### 安装

```bash
claude install-skill https://github.com/youzhou-ali/zectrix-skill.git
```

### 配置 API Key

1. 前往 [极趣云平台 - 开放API](https://cloud.zectrix.com/home/api-keys) 获取 API Key
2. 设置环境变量（任选其一）：

```bash
# 方式一：添加到 shell 配置（持久化）
echo 'export ZECTRIX_API_KEY="zt_你的key"' >> ~/.zshrc

# 方式二：Claude Code settings.json
# 在 env 块中添加 ZECTRIX_API_KEY
```

### 使用示例

```
/zectrix-device 查看我的设备列表
/zectrix-device 推送文本到设备：今日天气晴，25°C
/zectrix-device 新建待办：明天下午3点开会
/zectrix-device 清空设备上的所有页面
```

---

## English

### Overview

`zectrix-device` is a [Claude Code](https://claude.com/claude-code) Skill for managing IoT devices through the Zectrix Cloud Open API.

### Features

- **Device Management** — List bound devices
- **Todo CRUD** — Create, read, update, delete todos; toggle completion
- **Display Push** — Push images, text, or structured text (title + body) to e-ink devices
- **Page Management** — Delete specific pages or clear all pages

### Installation

```bash
claude install-skill https://github.com/youzhou-ali/zectrix-skill.git
```

### Configure API Key

1. Get your API Key from [Zectrix Cloud - Open API](https://cloud.zectrix.com/home/api-keys)
2. Set the environment variable:

```bash
# Option 1: Add to shell profile (persistent)
echo 'export ZECTRIX_API_KEY="zt_your_key"' >> ~/.zshrc

# Option 2: Claude Code settings.json env block
```

### Usage Examples

```
/zectrix-device list my devices
/zectrix-device push text to device: Hello World!
/zectrix-device create todo: meeting at 3pm tomorrow
/zectrix-device clear all pages on device
```

---

## API Reference

See [references/api-docs.md](references/api-docs.md) for the complete API documentation (10 endpoints).

## License

MIT
