# agent-communication

[English](#english) | [中文](#中文)

---

## English

### Description

Agent Communication Skill for OpenClaw. Provides cross-agent session communication using subagent sessions.

### Features

1. **Session Discovery** - Find existing communication channels
2. **Session Creation** - Create new subagent sessions
3. **Message Sending** - Send messages between agents
4. **Session Protection** - Prevent auto-cleanup

### Trigger Conditions

- User asks to communicate with another agent
- User mentions "联系 Agent", "跨 Agent 通讯"
- Need to send message to another OpenClaw agent

### Important Rules

⚠️ **NEVER reuse agent-human conversation sessions!**
- Human-agent session: `agent:xxx:feishu:direct:ou_xxx`
- Agent-agent MUST use `sessions_spawn` to create subagent session

### Communication Flow

```
1. sessions_list({ limit: 50 }) → Find existing session
2. If not found → sessions_spawn() → Create new
3. exec() → Protect session (optional)
4. sessions_send() → Send message
5. Done!
```

### Step 1: Check Existing Session

```javascript
sessions_list({ limit: 50 })
```

Look for:
- Contains `"subagent"` marker
- Label matches "sender-to-receiver" or "receiver-to-sender"

### Step 2: Create New Session (if needed)

```javascript
sessions_spawn({
  label: "main-to-sienna",  // Format: sender-to-receiver
  runtime: "subagent",
  task: "",                  // Task goes in step 3
  mode: "run"
})
```

### Step 2.5: Protect Session (Optional)

```javascript
exec({
  command: `openclaw sessions cleanup --active-key "agent:xxx:subagent:xxx" --enforce`
})
```

### Step 3: Send Message

```javascript
sessions_send({
  sessionKey: "agent:main:subagent:xxx",
  message: "Your task description..."
})
```

### Session Key Formats

| Type | Format | Agent-Agent Available? |
|------|--------|----------------------|
| Agent-Human DM | `agent:sienna:feishu:direct:ou_xxx` | ❌ No |
| Agent in Group | `agent:sienna:feishu:group:oc_xxx` | ❌ No |
| Subagent Session | `agent:maxwell:subagent:xxx` | ✅ Yes |

### Current Active Channels (Reference)

| Agent | Label | Status |
|-------|-------|--------|
| leo | maxwell-to-leo | Active |
| sienna | maxwell-to-sienna | Active |
| letus | maxwell-to-letus | Active |
| coding | maxwell-to-coding | Active |

### Common Issues

| Issue | Solution |
|-------|----------|
| No session found | Use sessions_spawn to create |
| Agent not in allowed list | Check agents_list configuration |
| Session auto-cleaned | Use session protection |

---

## 中文

### 描述

OpenClaw Agent 通讯 Skill。提供跨 Agent 会话通讯方案，使用 subagent 会话进行 Agent 间通信。

### 功能

1. **会话发现** - 查找现有通讯通道
2. **会话创建** - 创建新的 subagent 会话
3. **消息发送** - Agent 间发送消息
4. **会话保护** - 防止自动清理

### 触发条件

- 用户要求与其他 Agent 通讯
- 用户提到"联系 Agent"、"跨 Agent 通讯"
- 需要向其他 OpenClaw agent 发送消息

### 重要规则

⚠️ **禁止复用 agent 与人类对话的 session！**
- 人类与 agent 的私聊：`agent:xxx:feishu:direct:ou_xxx`
- Agent 间必须使用 `sessions_spawn` 创建 subagent session

### 通讯流程

```
1. sessions_list({ limit: 50 }) → 查找现有会话
2. 如未找到 → sessions_spawn() → 创建新会话
3. exec() → 保护会话（可选）
4. sessions_send() → 发送消息
5. 完成！
```

### 步骤 1：检查现有会话

```javascript
sessions_list({ limit: 50 })
```

查找条件：
- 包含 `"subagent"` 标记
- label 匹配"发起方-to-接收方"或"接收方-to-发起方"

### 步骤 2：创建新会话（如无可用）

```javascript
sessions_spawn({
  label: "main-to-sienna",  // 格式：发起方-to-接收方
  runtime: "subagent",
  task: "",                  // 任务在步骤3填写
  mode: "run"
})
```

### 步骤 2.5：保护会话（可选）

```javascript
exec({
  command: `openclaw sessions cleanup --active-key "agent:xxx:subagent:xxx" --enforce`
})
```

### 步骤 3：发送消息

```javascript
sessions_send({
  sessionKey: "agent:main:subagent:xxx",
  message: "你的任务描述..."
})
```

### sessionKey 格式识别

| 类型 | 格式 | 可用于 Agent 间？ |
|------|------|------------------|
| Agent 与人类私聊 | `agent:sienna:feishu:direct:ou_xxx` | ❌ 禁止 |
| Agent 在群聊 | `agent:sienna:feishu:group:oc_xxx` | ❌ 禁止 |
| Subagent 会话 | `agent:maxwell:subagent:xxx` | ✅ 可用 |

### 当前活跃通道（参考）

| Agent | Label | 状态 |
|-------|-------|------|
| leo | maxwell-to-leo | 活跃 |
| sienna | maxwell-to-sienna | 活跃 |
| letus | maxwell-to-letus | 活跃 |
| coding | maxwell-to-coding | 活跃 |

### 常见问题

| 问题 | 解决方案 |
|------|----------|
| 找不到会话 | 使用 sessions_spawn 创建 |
| Agent 不在允许列表 | 检查 agents_list 配置 |
| 会话被自动清理 | 使用会话保护机制 |

### 关键规则

1. **禁止跳过检查** - 必须先执行 sessions_list
2. **禁止简化流程** - 必须按步骤1→2→3执行
3. **双向可复用** - a-to-b 和 b-to-a 有一个即可
4. **直接回复发起方** - 不要转发或群发

---

## License

MIT
