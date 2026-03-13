---
name: antigravity-proxy
description: Set up and manage Antigravity Claude Proxy for multi-account Claude Code access through Google Cloud. Use when configuring proxy servers, managing API routing, load balancing, or optimizing Claude Code connectivity.
origin: community
---

# Antigravity Claude Proxy Skill

Configure and manage the Antigravity Claude Proxy — a Node.js proxy server that bridges the Anthropic Messages API with Google's Generative AI and Antigravity's Cloud Code. Enables Claude Code CLI and other Anthropic-compatible tools to access Claude and Gemini models through Google Cloud with intelligent multi-account load balancing.

## When to Activate

- Setting up Claude Code with alternative API routing
- Configuring multi-account load balancing for Claude access
- Managing proxy servers for AI model access
- Optimizing API connectivity and rate limit handling
- Setting up web dashboards for monitoring AI API usage
- Configuring OAuth authentication for Google Cloud services

## Architecture Overview

```
Claude Code CLI
    ↓
Express Server (Port 8080)
    ↓
Multi-Account Manager (Smart Load Balancing)
    ↓
Format Converter (Anthropic → Google → Anthropic)
    ↓
CloudCode Client (Google Generative AI API)
    ↓
Antigravity Cloud Code API
```

## Quick Start

### Installation

```bash
# Option 1: NPX (no install)
npx antigravity-claude-proxy@latest start

# Option 2: Global NPM
npm install -g antigravity-claude-proxy@latest
antigravity-claude-proxy start

# Option 3: From source
git clone https://github.com/Infopibe/antigravity-claude-proxy.git
cd antigravity-claude-proxy
npm install
npm start
```

### Add Account

```bash
acc accounts add
```

### Configure Claude Code

```bash
export ANTHROPIC_BASE_URL=http://localhost:8080
export ANTHROPIC_AUTH_TOKEN=test
claude
```

### Open Dashboard

```bash
acc ui
```

## Load Balancing Strategies

### Hybrid Strategy (Default)
Multi-signal scoring using health, quota, and freshness metrics:
1. Filter out rate-limited, cooling-down, and invalid accounts
2. Score each account: Health (success/failure history) + Quota (% remaining) + Freshness (LRU)
3. Weighted scoring: health 2×, quota 1×, freshness 1×
4. Select highest-scoring account

### Sticky Strategy (Cache-Optimized)
- Stays on same account until rate-limited
- Best for prompt caching scenarios
- LRU tracking for freshness

### Round-Robin Strategy (Load-Balanced)
- Cycles through accounts sequentially
- Simple, fair distribution across accounts

## Configuration

Configuration file: `~/.config/antigravity-proxy/config.json`

| Setting | Default | Purpose |
|---------|---------|---------|
| `port` | 8080 | Server port |
| `apiKey` | "" | Optional API key for endpoints |
| `webuiPassword` | "" | Optional WebUI password |
| `maxRetries` | 5 | Max retry attempts |
| `maxAccounts` | 10 | Max accounts allowed |
| `accountSelection.strategy` | "hybrid" | Load balancing strategy |

## Security Considerations

⚠️ **Important Security Notes:**

1. **API Key Protection**: Always set `apiKey` in production to prevent unauthorized access
2. **WebUI Password**: Set `webuiPassword` to protect the dashboard
3. **Network Exposure**: Bind to localhost only unless you need remote access
4. **Account Credentials**: OAuth tokens are cached securely; never share token files
5. **Terms of Service**: Review Google's ToS before using — account risk exists

## Key Features

- **Full Anthropic API Compatibility**: `/v1/messages`, `/v1/models` endpoints
- **Extended Thinking Support**: Claude 3.5 Sonnet thinking blocks
- **Streaming**: Real-time SSE event streaming
- **Multi-Account Pool**: Up to 10 accounts with smart rotation
- **Rate Limit Handling**: Automatic cooldowns and account switching
- **Web Dashboard**: Real-time monitoring and configuration
- **CLI Tool**: Simple commands (`acc start`, `acc accounts add`, etc.)

## Reference

- **Repository**: https://github.com/Infopibe/antigravity-claude-proxy
- **License**: MIT
- **Node.js**: ≥18.0.0
- **Dependencies**: Express, better-sqlite3, undici, async-mutex
