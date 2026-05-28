---
name: qwen-model-integration
description: Integrate Alibaba Cloud Qwen (通义千问) LLM models into Go applications using DashScope API. Covers environment configuration, request structure, SSE streaming, thinking mode control, and multimodal support. Use when calling Qwen models, configuring DashScope API, or implementing AI chat with Go/Gin.
---

# Qwen Model Integration (阿里云千问模型集成)

## 环境变量配置

```bash
# API Key（二选一）
QIANWEN_API_KEY=sk-xxx
DASHSCOPE_API_KEY=sk-xxx

# 文本模型（默认 qwen-plus）
QIANWEN_TEXT_MODEL=qwen-plus
QIANWEN_MODEL=qwen-plus  # 向后兼容

# 视觉/多模态模型（默认 qwen3.5-flash）
QIANWEN_VISION_MODEL=qwen3.5-flash
QIANWEN_OMNI_MODEL=qwen3.5-flash
```

## 模型选择回退链

```go
func resolveModel(defaultModel string, envKeys ...string) string {
    for _, key := range envKeys {
        if m := strings.TrimSpace(os.Getenv(key)); m != "" {
            return m
        }
    }
    return defaultModel
}

// 使用示例
// 文本模型：QIANWEN_TEXT_MODEL -> QIANWEN_MODEL -> "qwen-plus"
model := resolveModel("qwen-plus", "QIANWEN_TEXT_MODEL", "QIANWEN_MODEL")

// 视觉模型：QIANWEN_VISION_MODEL -> QIANWEN_OMNI_MODEL -> "qwen3.5-flash"
model := resolveModel("qwen3.5-flash", "QIANWEN_VISION_MODEL", "QIANWEN_OMNI_MODEL")
```

## API 端点与认证

- **端点**: `https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`
- **认证**: `Authorization: Bearer {API_KEY}`
- **Content-Type**: `application/json`

## 数据结构

### 请求结构

```go
// 消息内容（支持纯文本或多模态）
type QwenOmniMessageContent struct {
    Type     string `json:"type"`
    Text     string `json:"text,omitempty"`
    ImageURL *struct {
        URL string `json:"url"`
    } `json:"image_url,omitempty"`
}

// 消息
type QwenOmniMessage struct {
    Role    string      `json:"role"`
    Content interface{} `json:"content"` // string 或 []QwenOmniMessageContent
}

// 流式选项
type QwenOmniStreamOptions struct {
    IncludeUsage bool `json:"include_usage"`
}

// 请求体
type QwenOmniRequest struct {
    Model          string                 `json:"model"`
    Messages       []QwenOmniMessage      `json:"messages"`
    Stream         bool                   `json:"stream"`
    StreamOptions  *QwenOmniStreamOptions `json:"stream_options,omitempty"`
    EnableThinking bool                   `json:"enable_thinking,omitempty"` // 控制思考模式
}
```

### 响应结构

```go
// 流式响应的单个 chunk
type QwenOmniStreamChunk struct {
    Choices []struct {
        Delta struct {
            Content string `json:"content"`
        } `json:"delta"`
    } `json:"choices"`
}
```

## 发起请求

### 非流式请求

```go
func callQwenNonStream(message string) (string, error) {
    apiKey := os.Getenv("QIANWEN_API_KEY")
    if apiKey == "" {
        apiKey = os.Getenv("DASHSCOPE_API_KEY")
    }
    if apiKey == "" {
        return "", errors.New("未配置 API Key")
    }

    model := resolveModel("qwen-plus", "QIANWEN_TEXT_MODEL", "QIANWEN_MODEL")

    reqBody := QwenOmniRequest{
        Model:  model,
        Stream: false,
        Messages: []QwenOmniMessage{
            {Role: "system", Content: "你是一个助手。"},
            {Role: "user", Content: message},
        },
    }

    jsonData, _ := json.Marshal(reqBody)
    req, _ := http.NewRequest("POST",
        "https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions",
        bytes.NewBuffer(jsonData))
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("Authorization", "Bearer "+apiKey)

    client := &http.Client{Timeout: 30 * time.Second}
    resp, err := client.Do(req)
    if err != nil {
        return "", err
    }
    defer resp.Body.Close()

    if resp.StatusCode != http.StatusOK {
        bodyBytes, _ := io.ReadAll(resp.Body)
        return "", fmt.Errorf("API 错误 (HTTP %d): %s", resp.StatusCode, string(bodyBytes))
    }

    // 解析响应
    var result struct {
        Choices []struct {
            Message struct {
                Content string `json:"content"`
            } `json:"message"`
        } `json:"choices"`
    }
    json.NewDecoder(resp.Body).Decode(&result)
    return result.Choices[0].Message.Content, nil
}
```

### 流式请求（SSE）

```go
func callQwenStream(message string, onChunk func(chunk string)) (string, error) {
    apiKey := os.Getenv("QIANWEN_API_KEY")
    if apiKey == "" {
        apiKey = os.Getenv("DASHSCOPE_API_KEY")
    }
    if apiKey == "" {
        return "", errors.New("未配置 API Key")
    }

    model := resolveModel("qwen3.5-flash", "QIANWEN_VISION_MODEL", "QIANWEN_OMNI_MODEL")

    reqBody := QwenOmniRequest{
        Model:          model,
        Stream:         true,
        StreamOptions:  &QwenOmniStreamOptions{IncludeUsage: true},
        EnableThinking: false, // 关闭思考模式，降低首 token 延迟
        Messages: []QwenOmniMessage{
            {Role: "system", Content: "你是一个助手。"},
            {Role: "user", Content: message},
        },
    }

    jsonData, _ := json.Marshal(reqBody)
    req, _ := http.NewRequest("POST",
        "https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions",
        bytes.NewBuffer(jsonData))
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("Authorization", "Bearer "+apiKey)

    client := &http.Client{Timeout: 120 * time.Second}
    resp, err := client.Do(req)
    if err != nil {
        return "", err
    }
    defer resp.Body.Close()

    if resp.StatusCode != http.StatusOK {
        bodyBytes, _ := io.ReadAll(resp.Body)
        return "", fmt.Errorf("API 错误 (HTTP %d): %s", resp.StatusCode, string(bodyBytes))
    }

    // 解析 SSE 流
    reader := bufio.NewReader(resp.Body)
    var replyBuilder strings.Builder

    for {
        line, err := reader.ReadString('\n')
        if err != nil {
            if err == io.EOF {
                break
            }
            return "", err
        }

        line = strings.TrimSpace(line)
        if line == "" || strings.HasPrefix(line, "event:") {
            continue
        }
        if !strings.HasPrefix(line, "data:") {
            continue
        }

        data := strings.TrimSpace(strings.TrimPrefix(line, "data:"))
        if data == "" || data == "[DONE]" {
            continue
        }

        var chunk QwenOmniStreamChunk
        if err := json.Unmarshal([]byte(data), &chunk); err != nil {
            continue
        }
        if len(chunk.Choices) == 0 {
            continue
        }

        deltaContent := chunk.Choices[0].Delta.Content
        if deltaContent != "" {
            replyBuilder.WriteString(deltaContent)
            if onChunk != nil {
                onChunk(deltaContent)
            }
        }
    }

    return strings.TrimSpace(replyBuilder.String()), nil
}
```

## 思考模式控制

### 关闭思考模式（推荐用于生产环境）

```go
reqBody := QwenOmniRequest{
    Model:          "qwen3.5-flash",
    Stream:         true,
    EnableThinking: false, // 关闭思维链，大幅降低首 token 延迟
    Messages:       messages,
}
```

### 开启思考模式

```go
reqBody := QwenOmniRequest{
    Model:          "qwen3.5-flash",
    Stream:         true,
    EnableThinking: true, // 开启思维链，适合复杂推理
    Messages:       messages,
}
```

**说明**：
- `EnableThinking: false` - 不输出思考过程，响应更快，适合日常问答
- `EnableThinking: true` - 输出详细推理过程，适合复杂问题

## 多模态支持

### 纯文本

```go
reqBody.Messages = []QwenOmniMessage{
    {Role: "system", Content: systemPrompt},
    {Role: "user", Content: "纯文本消息"},
}
```

### 文本 + 单图

```go
userContent := []QwenOmniMessageContent{
    {Type: "text", Text: message},
    {Type: "image_url", ImageURL: &struct{ URL string }{URL: imageURL}},
}

reqBody.Messages = []QwenOmniMessage{
    {Role: "system", Content: systemPrompt},
    {Role: "user", Content: userContent},
}
```

### 文本 + 多图

```go
contentParts := []QwenOmniMessageContent{
    {Type: "text", Text: message},
}
for _, imgURL := range imageURLs {
    if imgURL != "" {
        contentParts = append(contentParts, QwenOmniMessageContent{
            Type: "image_url",
            ImageURL: &struct{ URL string }{URL: imgURL},
        })
    }
}

reqBody.Messages = append(reqBody.Messages, QwenOmniMessage{
    Role:    "user",
    Content: contentParts,
})
```

## 多轮对话

```go
// 构建消息列表：system + 历史对话 + 当前消息
messages := []QwenOmniMessage{
    {Role: "system", Content: systemPrompt},
}

// 追加历史消息
for _, record := range history {
    role := record.Role
    if role == "ai" {
        role = "assistant"
    }
    messages = append(messages, QwenOmniMessage{
        Role:    role,
        Content: record.Content,
    })
}

// 添加当前用户消息
messages = append(messages, QwenOmniMessage{
    Role:    "user",
    Content: currentMessage,
})

reqBody.Messages = messages
```

## Gin SSE 推送

```go
func (ctrl *AIController) StreamHandler(c *gin.Context) {
    // 设置 SSE 响应头
    c.Header("Content-Type", "text/event-stream")
    c.Header("Cache-Control", "no-cache")
    c.Header("Connection", "keep-alive")
    c.Header("X-Accel-Buffering", "no") // 关闭 Nginx 缓冲

    flusher, ok := c.Writer.(http.Flusher)
    if !ok {
        c.JSON(500, gin.H{"error": "不支持流式输出"})
        return
    }

    _, err := callQwenStream(message, func(chunk string) {
        chunkJSON, _ := json.Marshal(chunk)
        fmt.Fprintf(c.Writer, "data: %s\n\n", chunkJSON)
        flusher.Flush()
    })
    if err != nil {
        errJSON, _ := json.Marshal(err.Error())
        fmt.Fprintf(c.Writer, "event: error\ndata: %s\n\n", errJSON)
        flusher.Flush()
        return
    }

    // 发送结束标志
    fmt.Fprintf(c.Writer, "data: [DONE]\n\n")
    flusher.Flush()
}
```

## 关键注意事项

1. **超时设置**: 流式输出 90-120 秒，非流式 30 秒
2. **SSE 格式**: `data: {json}\n\n`，结束标志 `data: [DONE]\n\n`
3. **Nginx 配置**: 必须设置 `X-Accel-Buffering: no` 关闭缓冲
4. **思考模式**: 生产环境建议 `EnableThinking: false` 降低延迟
5. **错误处理**: 检查 HTTP 状态码、JSON 解析、空响应
6. **流式解析**: 跳过空行和 `event:` 行，只处理 `data:` 前缀
7. **Content 类型**: 纯文本用 `string`，多模态用 `[]QwenOmniMessageContent`
