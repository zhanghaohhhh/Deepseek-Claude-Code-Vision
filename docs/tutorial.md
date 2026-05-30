# DeepSeek + Claude Code 也能看图了！保姆级视觉识别配置教程

## 为什么需要这个教程？

Claude Code 是目前最强的 AI 编程助手之一，很多人为了性价比选择 **DeepSeek V4** 作为底层模型。省钱了，但有一个致命缺陷：

> **DeepSeek 不支持图片输入。** 截图里的报错、设计稿、架构图、表格……统统看不了。

虽然 DeepSeek 正在灰度测试识图模式，但在 API 端开放之前，我们就靠这套方案撑过去。

本文教你用 **豆包视觉模型** 给 Claude Code 装上"眼睛"，全程 5 分钟搞定，不换模型、不动配置。

---

## 方案原理

```
你拖入图片
    ↓
Claude Code (DeepSeek) 拿到图片文件路径
    ↓
转 base64 → 调豆包视觉 API（独立的 HTTP 请求）
    ↓
豆包返回文字描述
    ↓
Claude Code 基于描述继续用 DeepSeek 回答你
```

**DeepSeek 仍然是你的主力模型**，豆包视觉只是充当一个"外挂眼睛"，用完即走。

---

## 第一步：注册火山引擎并获取 API

### 1.1 注册账号

打开 [火山引擎控制台](https://console.volcengine.com/)，注册/登录（支持抖音/手机号）。

### 1.2 开通豆包视觉模型

1. 进入 **火山方舟 → 模型推理**
2. 在模型列表中搜索 `doubao-seed-1-6-vision-250815`
3. 点击 **创建推理接入点**，随意命名（如 `vision-for-claude`）
4. 拿到 **Endpoint ID**，格式类似：`ep-m-2026xxxxxxxxx-xxxxx`

> **模型怎么选？**
> - 推荐 `doubao-seed-1-6-vision-250815` — 稳定可靠
> - 想省钱用 `doubao-seed-2-0-lite-260215` — 更便宜
> - 有预算用 `doubao-seed-2-0-pro-260215` — 最强

### 1.3 获取 API Key

进入 **API Key 管理**，点击 **创建 API Key**，复制保存。格式类似：`ark-xxxxxxxxxxxxx`

> 新用户通常有免费额度，日常使用基本不花钱。视觉模型每次识别只需要几分钱。

---

## 第二步：配置 Claude Code

打开 Claude Code 的全局设置文件 `~/.claude/settings.json`（Windows 在 `C:\Users\你的用户名\.claude\settings.json`）。

在 `env` 块中添加三个环境变量：

```json
{
  "env": {
    "DOUBAO_API_KEY": "你的API Key",
    "DOUBAO_VISION_MODEL": "你的Endpoint ID",
    "DOUBAO_VISION_ENDPOINT": "https://ark.cn-beijing.volces.com/api/v3/chat/completions"
  }
}
```

> 如果已有其他 env 配置，把这三个**合并进去**，不要创建重复的 env 块。

放一张正确配置的截图：（替换成你自己的）

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_MODEL": "deepseek-v4-pro[1m]",
    "DOUBAO_API_KEY": "ark-xxxxxxxxxxxxxxxx",
    "DOUBAO_VISION_MODEL": "ep-m-2026xxxxxxxxx-xxxxx",
    "DOUBAO_VISION_ENDPOINT": "https://ark.cn-beijing.volces.com/api/v3/chat/completions"
  }
}
```

---

## 第三步：安装 Vision Skill

### 3.1 下载 Skill

将以下内容保存为 `~/.claude/skills/vision/SKILL.md`：

```markdown
---
name: vision
description: 识别图片内容 — 调用豆包视觉模型理解图片中的文字、主体、场景
---

# Vision — 图片识别

解决了 DeepSeek 不支持多模态的问题：把图片通过豆包视觉 API 识别后，将文字描述返回给 Claude Code。

## 使用方式

- 直接拖图片进对话
- 告诉 AI 图片文件路径
- 告诉 AI 图片 URL

AI 会自动将图片发送到豆包视觉模型，返回描述。

## 工作流程（给 AI 看的操作指令）

当用户提供图片时：

1. 用 `base64 -w0 图片路径` 将图片转 base64
2. 构建 JSON 请求：

```bash
cat > /tmp/vision_req.json <<JSONEOF
{
  "model": "$DOUBAO_VISION_MODEL",
  "messages": [{
    "role": "user",
    "content": [
      {"type": "text", "text": "详细描述这张图片，包括文字、物体、场景"},
      {"type": "image_url", "image_url": {"url": "data:image/png;base64,$B64"}}
    ]
  }],
  "max_tokens": 1000
}
JSONEOF
```

3. 调用 API：

```bash
curl -s "$DOUBAO_VISION_ENDPOINT" \
  -H "Authorization: Bearer $DOUBAO_API_KEY" \
  -H "Content-Type: application/json" \
  -d @/tmp/vision_req.json
```

4. 从返回的 JSON 中提取 `choices[0].message.content` 即为图片描述

5. 如果图片超过 5MB，用 `magick input.png -resize 50% output.png` 先压缩
```

### 3.2 创建目录并保存

```bash
mkdir -p ~/.claude/skills/vision
# 将上面的内容保存为 ~/.claude/skills/vision/SKILL.md
```

---

## 第四步：验证

重启 Claude Code，然后拖一张图片进去。

```
[Image #1] 这是什么？
```

AI 会返回：

```
这是一张 xxx 的图片，图中包含……
```

如果成功识别，说明配置完成。如果失败，检查：

- [ ] `DOUBAO_VISION_MODEL` 填的是 **Endpoint ID**（不是模型名）
- [ ] Endpoint ID 格式是 `ep-m-xxxxxxxxx-xxxxx`
- [ ] `DOUBAO_VISION_ENDPOINT` 末尾是 `/chat/completions`（不是 `/responses`）
- [ ] API Key 没有过期

---

## 进阶玩法

### 识别特定内容

如果你想识别图片中的特定内容，可以在对话中说清楚需求，比如"识别图中的所有文字"、"这张图里的报错信息是什么"、"描述这个 UI 界面的布局结构"。

### 配合截图调试

开发中遇到 Bug，截图发给 Claude Code，它能读懂报错堆栈、分析 UI 异常。

### 识别图表数据

产品发来一张 Excel 表格截图，Claude Code 可以帮你提取数据、转换成 JSON 或 CSV。

---

## 常见问题

### Q: 豆包要花钱吗？

A: 新用户有免费额度。视觉模型每次识别约几分钱，日常使用几乎不产生费用。

### Q: 为什么不直接用 Claude 官方模型？

A: Claude 官方模型支持原生看图，但价格更高。如果你已经在用 DeepSeek，这套方案最省钱。

### Q: DeepSeek 什么时候能原生看图？

A: DeepSeek V4 已在 Web 端灰度测试识图模式（2026年4月底），API 端预计近期开放。届时这个 Skill 就可以退休了。

### Q: 能用别的视觉模型吗？

A: 可以，原理一样。换成通义千问、GPT-4o 或其他模型的 API 即可，只需修改环境变量和请求格式。

---

## 总结

| 步骤 | 内容 | 耗时 |
|---|---|---|
| 1 | 注册火山引擎，开通豆包视觉 | 3 分钟 |
| 2 | 配置 settings.json 环境变量 | 1 分钟 |
| 3 | 安装 Vision Skill | 1 分钟 |
| 4 | 验证 | 10 秒 |

全程 5 分钟，让 DeepSeek + Claude Code 从此能看图。

---

## 附录：完整 SKILL.md 文件

点击下载：[SKILL.md](./SKILL.md)

（将本教程目录下的 `SKILL.md` 直接放到 `~/.claude/skills/vision/` 即可）

---

*本文写于 2026年5月。如果 DeepSeek 已支持原生识图，请忽略本教程，恭喜你等到那天了！*
