# Agent Communication Examples

## Basic Usage

### Example 1: Main contacts Maxwell

```javascript
// Step 1: Check for existing session
const sessions = sessions_list({ limit: 50 });
// Look for session with label "main-to-maxwell" or "maxwell-to-main"

// Step 2: Create new session if not found
const spawnResult = sessions_spawn({
  label: "main-to-maxwell",
  runtime: "subagent",
  task: "",
  mode: "run"
});
// Returns: { childSessionKey: "agent:main:subagent:xxx", ... }

// Step 3: Send message
const sendResult = sessions_send({
  sessionKey: "agent:main:subagent:xxx",
  message: "请给我今天的投资日报"
});
```

### Example 2: Maxwell contacts Letus (weather query)

```javascript
// Maxwell wants to ask Letus about weather
sessions_spawn({
  label: "maxwell-to-letus",
  runtime: "subagent",
  task: "",
  mode: "run"
});

// Send the actual query
sessions_send({
  sessionKey: "agent:maxwell:subagent:xxx",
  message: "letus, 明天天气怎么样？"
});
```

### Example 3: Protect session from cleanup

```javascript
// After creating session, protect it
exec({
  command: 'openclaw sessions cleanup --active-key "agent:main:subagent:36417b0d-15fa-4376-a651-f5132c60b243" --enforce'
});
```

## Complete Flow Example

```javascript
async function contactAgent(sender, receiver, message) {
  // 1. List all sessions
  const allSessions = sessions_list({ limit: 50 });
  
  // 2. Find existing session
  const targetLabel = `${sender}-to-${receiver}`;
  const reverseLabel = `${receiver}-to-${sender}`;
  
  let sessionKey = null;
  for (const session of allSessions) {
    if (session.key.includes('subagent') && 
        (session.label === targetLabel || session.label === reverseLabel)) {
      sessionKey = session.key;
      break;
    }
  }
  
  // 3. Create if not found
  if (!sessionKey) {
    const spawnResult = sessions_spawn({
      label: targetLabel,
      runtime: 'subagent',
      task: '',
      mode: 'run'
    });
    sessionKey = spawnResult.childSessionKey;
    
    // Protect the session
    exec({
      command: `openclaw sessions cleanup --active-key "${sessionKey}" --enforce`
    });
  }
  
  // 4. Send message
  const result = sessions_send({
    sessionKey: sessionKey,
    message: message
  });
  
  return result;
}

// Usage
contactAgent('main', 'maxwell', '请给我今天的投资日报');
```

## Session Key Format

```
agent:{agentId}:subagent:{uuid}

Examples:
- agent:main:subagent:36417b0d-15fa-4376-a651-f5132c60b243
- agent:maxwell:subagent:9d519dc9-0239-4284-9037-3ed4bccd486d
```

## Common Agent Labels

| Agent | Description |
|-------|-------------|
| main | Main agent |
| maxwell | Investment/Finance agent |
| coding | Coding agent |
| sienna | Writing agent |
| letus | General assistant |
| leo | Research agent |

## Troubleshooting

### Issue: "No session found with label"

**Cause:** Session doesn't exist yet

**Solution:** Use sessions_spawn to create a new one

### Issue: "Agent not in allowed list"

**Cause:** Target agent not in agents_list configuration

**Solution:** Update OpenClaw configuration to add the agent

### Issue: Session gets cleaned up

**Cause:** Automatic session cleanup

**Solution:** Use session protection command after creation
