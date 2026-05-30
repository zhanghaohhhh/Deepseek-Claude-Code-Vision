# DeepSeek + Claude Code Vision Skill

> 让 DeepSeek 用户也能在 Claude Code 中识别图片 🔥

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 这是什么？

用 Claude Code + DeepSeek 很爽，但 DeepSeek **不支持图片输入**——截图里的报错、设计稿、图表、表格全看不了。

这个 Skill 通过**豆包视觉模型**给 Claude Code 装上"眼睛"，5 分钟配置，直接拖图就能识别。

## 原理

```
你拖入图片 → 转 base64 → 调豆包视觉 API → 返回文字描述 → Claude Code 基于描述回答
```

DeepSeek 仍是主力模型，豆包只充当"外挂眼睛"，用完即走。

## 快速开始

### 1. 申请豆包视觉 API

[火山引擎控制台](https://console.volcengine.com/) → 模型推理 → 创建 `doubao-seed-1-6-vision-250815` 接入点 → 获取 Endpoint ID 和 API Key

### 2. 配置环境变量

在 `~/.claude/settings.json` 中添加：

```json
{
  "env": {
    "DOUBAO_API_KEY": "你的API Key",
    "DOUBAO_VISION_MODEL": "你的Endpoint ID",
    "DOUBAO_VISION_ENDPOINT": "https://ark.cn-beijing.volces.com/api/v3/chat/completions"
  }
}
```

### 3. 安装 Skill

```bash
mkdir -p ~/.claude/skills/vision
cp vision/SKILL.md ~/.claude/skills/vision/SKILL.md
```

### 4. 使用

直接在 Claude Code 中拖入图片，AI 自动识别。

## 支持模型

| 模型 | 特点 | 推荐 |
|---|---|---|
| `doubao-seed-1-6-vision-250815` | 稳定可靠 | ⭐ 推荐 |
| `doubao-seed-2-0-lite-260215` | 更便宜 | 省钱首选 |
| `doubao-seed-2-0-pro-260215` | 最强 | 预算充足 |

## 切换模型

随时可以换用其他视觉模型，只需修改 `~/.claude/settings.json` 中的环境变量：

### 换豆包其他模型（省钱 / 升级）

```json
{
  "env": {
    "DOUBAO_VISION_MODEL": "你的新Endpoint ID"
  }
}
```

去火山引擎重建一个接入点，选其他模型就行。

### 换其他厂商（通义千问 / GPT-4o）

改 `DOUBAO_VISION_ENDPOINT` 为对应厂商的 Chat Completions 地址，同时更新 `DOUBAO_VISION_MODEL` 和 `DOUBAO_API_KEY`。原理一样，格式兼容 OpenAI 即可。

> 配置修改后重启 Claude Code 生效。

## 文件结构

```
.
├── README.md          # 本文件
├── docs/
│   └── tutorial.md    # 完整教程
└── vision/
    └── SKILL.md       # 可安装的 Skill 文件
```

## 详细教程

见 [docs/tutorial.md](./docs/tutorial.md)，手把手从零开始。

## License

MIT
