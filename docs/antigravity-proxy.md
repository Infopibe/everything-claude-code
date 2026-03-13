# Antigravity Claude Proxy

Integration guide for the Antigravity Claude Proxy — a multi-account proxy server for Claude Code access through Google Cloud.

## Overview

The Antigravity Claude Proxy bridges the Anthropic Messages API with Google's Generative AI, enabling Claude Code CLI and other Anthropic-compatible tools to access Claude and Gemini models through Google Cloud with intelligent multi-account load balancing.

## Architecture

```
Claude Code CLI
    ↓
Express Server (Port 8080)
    ↓
Multi-Account Manager
    ├── Hybrid Strategy (health + quota + freshness scoring)
    ├── Sticky Strategy (cache-optimized)
    └── Round-Robin Strategy (load-balanced)
    ↓
Format Converter (Anthropic ↔ Google)
    ↓
CloudCode Client → Antigravity Cloud Code API
```

## Installation

```bash
# NPX (no install)
npx antigravity-claude-proxy@latest start

# Global NPM
npm install -g antigravity-claude-proxy@latest

# From source
git clone https://github.com/Infopibe/antigravity-claude-proxy.git
cd antigravity-claude-proxy
npm install
npm start
```

## Configuration

### Claude Code Integration

```bash
# Set environment variables
export ANTHROPIC_BASE_URL=http://localhost:8080
export ANTHROPIC_AUTH_TOKEN=test

# Start Claude Code
claude
```

### MCP Server Configuration

Add to your `.claude/settings.json` or `mcp-configs/mcp-servers.json`:

```json
{
  "antigravity-proxy": {
    "command": "npx",
    "args": ["-y", "antigravity-claude-proxy@latest", "start"],
    "env": {
      "PORT": "8080",
      "API_KEY": "your-optional-api-key"
    },
    "description": "Antigravity Claude Proxy for multi-account Claude access"
  }
}
```

### Account Management

```bash
# Add a new account (interactive OAuth)
acc accounts add

# List accounts
acc accounts list

# Remove an account
acc accounts remove

# Verify tokens
acc accounts verify
```

## Load Balancing

### Hybrid Strategy (Default)

The hybrid strategy uses multi-signal scoring:
- **Health Score** (weight: 2×): +1 per success, -10 per rate limit, -20 per failure, +10/hour recovery
- **Quota Score** (weight: 1×): Percentage of remaining API quota
- **Freshness Score** (weight: 1×): LRU-based recency tracking

### Sticky Strategy

Best for prompt caching — stays on the same account until rate-limited.

### Round-Robin Strategy

Simple sequential rotation through all available accounts.

## Web Dashboard

```bash
# Open the monitoring dashboard
acc ui
```

Features:
- Real-time account health and status
- Model quota monitoring with progress bars
- Live request log streaming
- Claude CLI settings editor
- Server configuration UI

## Security Hardening

1. **Set API Key**: Configure `apiKey` in `config.json` to protect endpoints
2. **Set WebUI Password**: Configure `webuiPassword` for dashboard access
3. **Bind to Localhost**: Only expose to `127.0.0.1` unless remote access is needed
4. **Use HTTPS**: Put behind a reverse proxy (nginx, Caddy) with TLS termination
5. **Monitor Logs**: Enable debug logging for security event auditing

## Key Features

| Feature | Description |
|---------|-------------|
| Full Anthropic API | Compatible with `/v1/messages` and `/v1/models` |
| Extended Thinking | Claude 3.5 Sonnet thinking blocks supported |
| Streaming | Real-time SSE event streaming |
| Multi-Account | Up to 10 accounts with smart rotation |
| Rate Limiting | Automatic cooldowns and account switching |
| Prompt Caching | Session-aware caching with sticky strategy |
| Web Dashboard | Real-time monitoring and management |

## Reference

- **Source**: https://github.com/Infopibe/antigravity-claude-proxy
- **NPM**: `antigravity-claude-proxy`
- **Node.js**: ≥18.0.0
- **License**: MIT
