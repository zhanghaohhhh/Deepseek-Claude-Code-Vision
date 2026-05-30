---
name: vision
description: 识别图片内容 — 调用豆包视觉模型，让非多模态模型也能看图
---

# Vision — 图片识别

当用户在 Claude Code 中发来图片，此 Skill 通过豆包视觉 API 识别内容，将文字描述返回给底层模型（适用于 DeepSeek 等不支持多模态的模型）。

## 触发条件

- 用户拖入图片文件
- 用户给出图片文件路径
- 用户给出图片 URL
- 用户说"看看这张图"、"识别这张图片"、"图里有什么"等

## 工作流程

### Step 1: 获取图片 base64

```bash
# 本地文件
B64=$(base64 -w0 "图片路径")
MIME=$(file -b --mime-type "图片路径")

# URL 图片：先下载
curl -s -o /tmp/vision_img "图片URL"
B64=$(base64 -w0 /tmp/vision_img)
MIME=$(file -b --mime-type /tmp/vision_img)
```

### Step 2: 构建请求并调用 API

```bash
cat > /tmp/vision_req.json <<JSONEOF
{
  "model": "$DOUBAO_VISION_MODEL",
  "messages": [{
    "role": "user",
    "content": [
      {"type": "text", "text": "详细描述这张图片，包括文字、物体、场景"},
      {"type": "image_url", "image_url": {"url": "data:$MIME;base64,$B64"}}
    ]
  }],
  "max_tokens": 1000
}
JSONEOF

curl -s "$DOUBAO_VISION_ENDPOINT" \
  -H "Authorization: Bearer $DOUBAO_API_KEY" \
  -H "Content-Type: application/json" \
  -d @/tmp/vision_req.json
```

### Step 3: 提取结果

返回 JSON 中 `choices[0].message.content` 即为图片描述，直接展示给用户。

## 注意事项

- 大图（>5MB）建议先压缩：`magick input.png -resize 50% output.png`
- 如果用户有具体需求（提取文字、分析 UI、识别报错），在 prompt 中替换 `"详细描述这张图片..."` 为对应提问
- 临时文件 `/tmp/vision_req.json` 和 `/tmp/vision_img` 用后可清理
