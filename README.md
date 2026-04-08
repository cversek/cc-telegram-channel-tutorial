# Telegram Channel for Claude Code — with Permission Relay

**Approve tool use from your phone while Claude works unattended.**

Claude Code v2.1.80+ introduced *Channels* — MCP servers that push external events into running sessions. The official Telegram plugin enables bidirectional messaging and, as of v0.0.2, remote permission relay. This tutorial walks through setup from zero to working, documents every failure mode we encountered, and shows how to build custom channel modifications.

> **CC Version**: v2.1.81+ | **Telegram Plugin**: v0.0.4+ | **Status**: Research Preview

---

## Security Warning

> **This tutorial is for LOCAL DEVELOPMENT AND TESTING ONLY.**
>
> Channel servers can read **all messages** in your Claude Code session. With permission relay enabled, they can approve or deny **any tool use** — including file writes, bash commands, and code edits.
>
> Before deploying any channel server beyond local development:
> - **Audit the code** — never run untrusted channel servers
> - **Never expose** channel servers to the public internet
> - **Restrict allowlists** to only trusted sender identities
> - **Understand** that permission relay grants remote tool-approval authority
> - A **full security review** is required for production use

---

## Freshness Notice

> Anthropic ships fast. This tutorial was written **March 23, 2026** and updated **April 8, 2026** (multi-bot setup, DPI workaround) against Claude Code v2.1.89 and telegram plugin v0.0.4. The Channels feature is a **research preview** — APIs, plugin interfaces, and launch flags may change without notice.
>
> Always check the official docs first: https://code.claude.com/docs/en/channels
>
> If the official plugin has evolved past what's described here, this tutorial still serves as a reference for understanding the channel architecture and building custom modifications.

---

## What You Get

- **Bidirectional messaging**: Send messages from Telegram → Claude reads and responds → reply appears on your phone
- **Permission relay**: When Claude needs to run a tool (Write, Bash, Edit), a prompt appears on your phone. Reply `yes <code>` or `no <code>` to approve or deny — no need to be at your terminal
- **Debugging knowledge**: Every failure mode we hit during development, documented with fixes

---

## Prerequisites

- **Claude Code v2.1.81+** (`claude --version`)
- **Bun runtime** (`bun --version`) — used by the Telegram plugin
- **claude.ai authentication** — Max, Team, or Enterprise plan. API key auth is **not supported** for channels
- **Telegram account** on your phone
- ~15 minutes

---

## Step-by-Step Setup

### Step 1: Update Your Plugin Marketplace

```bash
claude plugins marketplace update
```

**Why this matters**: The marketplace cache does **not** auto-update. Without this step, the Telegram plugin appears missing even though it's published. This is the #1 setup pitfall — we wasted 30 minutes on it.

Expected output:
```
Updating 2 marketplace(s)...
✔ Successfully updated 2 marketplace(s)
```

### Step 2: Create a Telegram Bot

1. Open Telegram on your phone
2. Search for **@BotFather** (has a blue verification checkmark)
3. Tap **Start** or send `/start`
4. Send `/newbot`
5. Choose a display name (e.g., `My Claude Bot`)
6. Choose a username — must end in `bot` (e.g., `my_claude_dev_bot`)
7. BotFather replies with your **bot token**

The token looks like: `1234567890:AAF-some-long-alphanumeric-string`

**Save this token** — you'll need it in Step 4.

### Step 3: Install the Official Plugin

Inside a running Claude Code session:

```
/plugin install telegram@claude-plugins-official
```

Expected:
```
✓ Installed telegram. Run /reload-plugins to activate.
```

**Error**: `Plugin "telegram" not found in any marketplace` → Go back to Step 1. Your marketplace cache is stale.

### Step 4: Configure Bot Token

In your Claude Code session:

```
/telegram:configure YOUR_BOT_TOKEN_HERE
```

This saves the token to `~/.claude/channels/telegram/.env`.

**Alternative**: Create the file manually:
```bash
mkdir -p ~/.claude/channels/telegram
echo "TELEGRAM_BOT_TOKEN=YOUR_BOT_TOKEN_HERE" > ~/.claude/channels/telegram/.env
chmod 600 ~/.claude/channels/telegram/.env
```

### Step 5: Launch Claude Code with Channels

**Exit your current session**, then relaunch with the `--channels` flag:

```bash
claude --channels plugin:telegram@claude-plugins-official
```

**Important**: The `--channels` flag is a **launch-time** setting. You cannot activate channels mid-session — you must exit and relaunch.

Verify the MCP server connected:
```
/mcp
```

You should see `telegram` with status `✔ connected`.

### Step 6: Pair Your Phone

1. **On your phone**: Open your bot in Telegram and send any message (e.g., "hello")
2. The bot replies with a **6-character pairing code** (e.g., `a3f1c9`)
3. **In Claude Code**: Run `/telegram:access pair a3f1c9` (use your actual code)
4. Lock down access: `/telegram:access policy allowlist`

After pairing, only your Telegram account can send messages to Claude through this bot.

### Step 7: Test Messaging

**From Telegram**: Send a message to your bot.

**In Claude Code**: You'll see it arrive as:
```xml
<channel source="plugin:telegram:telegram" chat_id="123456" message_id="5" user="yourname" ts="...">
Your message here
</channel>
```

Claude can reply using the `reply` tool — the response appears in your Telegram chat.

### Step 8: Test Permission Relay

When Claude needs to use a tool that requires approval (Write, Bash, Edit), **two things happen simultaneously**:

1. The **local terminal** shows the normal permission dialog
2. Your **Telegram** receives a message like:

```
🔐 Permission request [tbxkq] — Write: Create file /tmp/test.txt
Reply "yes tbxkq" or "no tbxkq"
```

Reply from your phone. **First answer wins** — whether you respond locally or via Telegram.

---

## Troubleshooting

### "Plugin not found in any marketplace"

**Cause**: Stale marketplace cache. Claude Code doesn't auto-refresh the plugin marketplace.

**Fix**:
```bash
claude plugins marketplace update
```

### MCP server shows "failed" or keeps disconnecting

**Cause**: Orphan Bun process from a previous session holding the bot token.

Telegram's Bot API only allows **one long-polling consumer per token**. When Claude Code crashes or you force-quit, the Bun subprocess can survive as a zombie, blocking the next session's connection attempt (HTTP 409 Conflict).

**Fix**:
```bash
# Kill all orphan channel server processes
pkill -f "bun.*server.ts"

# Then in Claude Code:
/mcp
# → Select the failed server → Reconnect
```

**Prevention**: Claude Code usually cleans up on normal exit. Orphans happen after crashes.

### Messages from Telegram don't appear in Claude Code

**Cause**: The channel is loaded as a regular MCP server, not as a *channel*.

Being listed in `.mcp.json` makes the server's tools available, but **does not activate channel event delivery**. The `--channels` flag at launch time is required.

**Fix**: Relaunch with `--channels`:
```bash
claude --channels plugin:telegram@claude-plugins-official
```

### Permission prompts don't reach Telegram

**Check plugin version**: Permission relay requires plugin v0.0.2+.
```bash
# Update to latest:
/plugin update telegram@claude-plugins-official
```

**Check CC version**: Permission relay requires Claude Code v2.1.81+.
```bash
claude --version
```

### "server not on the approved channels allowlist"

This warning appears for **custom/development** channels, not official plugins.

- **Official plugins**: Use `--channels plugin:name@marketplace`
- **Custom servers**: Use `--dangerously-load-development-channels server:name` and accept the dialog

### Channels feature not available

Channels require:
- **Max, Team, or Enterprise** subscription
- Server-side feature flags enabled for your account

**Check**:
```bash
cat ~/.claude.json | python3 -c "
import json, sys
d = json.load(sys.stdin)
gb = d.get('cachedGrowthBookFeatures', {})
print(f'Channels enabled: {gb.get(\"tengu_harbor\", False)}')
print(f'Permission relay: {gb.get(\"tengu_harbor_permissions\", False)}')
"
```

Both should print `True`.

---

## Multiple Bots: Per-Project Channel Configuration

**Added April 2026** — If you run multiple Claude Code instances (different projects, different agents), each can have its own Telegram bot. The key is the `TELEGRAM_STATE_DIR` environment variable.

### Why You Need This

The Telegram Bot API allows only **one long-polling consumer per bot token**. If two Claude Code sessions try to use the same bot, the second one gets HTTP 409 Conflict. You need separate bots for separate sessions.

### Setup

**1. Create a separate bot** via @BotFather for each project/agent.

**2. Set `TELEGRAM_STATE_DIR`** in each project's `.claude/settings.local.json`:

```json
{
  "env": {
    "TELEGRAM_STATE_DIR": "/path/to/your/project/.claude/channels/telegram"
  },
  "channelsEnabled": true,
  "enabledPlugins": {
    "telegram@claude-code-plugins": true
  }
}
```

**3. Create the state directory** with `.env` and `access.json`:

```bash
mkdir -p /path/to/your/project/.claude/channels/telegram

# Bot token
echo "TELEGRAM_BOT_TOKEN=YOUR_PROJECT_BOT_TOKEN" > /path/to/your/project/.claude/channels/telegram/.env
chmod 600 /path/to/your/project/.claude/channels/telegram/.env

# Access control
cat > /path/to/your/project/.claude/channels/telegram/access.json << 'EOF'
{
  "dmPolicy": "allowlist",
  "allowFrom": ["YOUR_TELEGRAM_USER_ID"],
  "groups": {},
  "pending": {}
}
EOF
```

**4. Launch with `--channels`**:

```bash
cd /path/to/your/project
claude --channels
```

Each session reads its own `TELEGRAM_STATE_DIR`, uses its own bot token, maintains its own access list. Multiple agents on the same machine run simultaneously without conflict.

### How It Works

The Telegram plugin (`server.ts`, line 26) checks `TELEGRAM_STATE_DIR` first, falling back to `~/.claude/channels/telegram/`:

```typescript
const STATE_DIR = process.env.TELEGRAM_STATE_DIR
  ?? join(homedir(), '.claude', 'channels', 'telegram')
```

CC injects `settings.local.json` env vars into the plugin's process environment, so `TELEGRAM_STATE_DIR` propagates automatically.

### Known Issue: `/telegram:access` Skill

The built-in `/telegram:access` skill **hardcodes** `~/.claude/channels/telegram/access.json` and does not read `TELEGRAM_STATE_DIR` ([#42641](https://github.com/anthropics/claude-code/issues/42641)). Workaround: edit `access.json` manually at your project's state directory instead of using the skill.

### Example: Two Agents, Two Bots

```
Agent A (~/project-alpha/)
  .claude/settings.local.json → TELEGRAM_STATE_DIR=~/project-alpha/.claude/channels/telegram
  .claude/channels/telegram/.env → TELEGRAM_BOT_TOKEN=111:AAA...
  Launch: cd ~/project-alpha && claude --channels

Agent B (~/project-beta/)
  .claude/settings.local.json → TELEGRAM_STATE_DIR=~/project-beta/.claude/channels/telegram
  .claude/channels/telegram/.env → TELEGRAM_BOT_TOKEN=222:BBB...
  Launch: cd ~/project-beta && claude --channels
```

Both run simultaneously. Messages to Bot A reach Agent A. Messages to Bot B reach Agent B. No conflicts.

---

## Network Issues: DPI / SNI Inspection

**Added April 2026** — Institutional networks (universities, corporate offices) may silently block Telegram Bot API traffic using deep packet inspection (DPI) with SNI filtering.

### Symptoms

- Bot token is correct, access configured, plugin loads — but **no messages arrive**
- No error messages anywhere (silent drop)
- Same setup works fine on home network or phone hotspot
- `curl https://api.telegram.org/bot<TOKEN>/getMe` hangs or times out

### Diagnosis

Test if the network blocks Telegram's API endpoint:

```bash
# Quick connectivity test
curl -v --max-time 5 https://api.telegram.org/bot<YOUR_TOKEN>/getMe

# If this hangs or returns connection reset, the network is blocking it
# If it returns JSON with bot info, the network is fine
```

SNI-based DPI inspects the TLS Client Hello packet's Server Name Indication field. When it sees `api.telegram.org`, the connection is dropped or reset — before any encrypted data is exchanged. The bot plugin retries silently, never surfacing an error.

### Workaround: Cloudflare WARP

[Cloudflare WARP](https://1.1.1.1/) tunnels all traffic through Cloudflare's network, bypassing SNI inspection:

```bash
# Install (macOS)
brew install cloudflare-warp

# Connect
warp-cli connect

# Verify
warp-cli status
# → Status update: Connected

# Test Telegram again
curl --max-time 5 https://api.telegram.org/bot<YOUR_TOKEN>/getMe
# → Should now return JSON
```

WARP is free, runs as a lightweight daemon, and doesn't noticeably affect latency. Leave it running whenever you're on an institutional network.

### Checking WARP Status Programmatically

```bash
# In your launch script or alias
if ! warp-cli status 2>/dev/null | grep -q "Connected"; then
    echo "WARNING: Cloudflare WARP not connected — Telegram may be blocked"
    echo "Run: warp-cli connect"
fi
```

### Related

- [#44395](https://github.com/anthropics/claude-code/issues/44395) — Our filed issue with full diagnostic and workaround

---

## Building Custom Channels

The official plugins cover Telegram and Discord. For anything else — webhook receivers, custom chat bridges, CI integrations, internal tools — you build a custom channel server.

### Architecture

```
Your External System (GitHub, Slack, webhooks, etc.)
    ↓ (HTTP, polling, WebSocket, etc.)
Your MCP Server (Bun or Node.js)
    ↕ stdio transport (stdin/stdout)
Claude Code session
```

### Minimal Custom Channel

A channel server is an MCP server that:

1. Declares the channel capability
2. Emits channel notifications (inbound events)
3. Optionally provides tools (outbound replies)
4. Optionally handles permission relay

```typescript
import { Server } from '@modelcontextprotocol/sdk/server/index.js'
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js'

const mcp = new Server(
  { name: 'my-channel', version: '1.0.0' },
  {
    capabilities: {
      tools: {},
      experimental: {
        'claude/channel': {},
        // Uncomment for permission relay:
        // 'claude/channel/permission': {},
      },
    },
    instructions: 'Your channel instructions here.',
  },
)

// Emit events to Claude:
// mcp.notification({
//   method: 'notifications/claude/channel',
//   params: { content: 'event text', meta: { key: 'value' } },
// })

await mcp.connect(new StdioServerTransport())
```

### The `await` Trap

**This is the most subtle bug you'll encounter building custom channels.**

MCP `setNotificationHandler` callbacks don't properly chain `await`ed async operations. Your handler returns before the awaited call executes — silently.

```typescript
// ❌ WRONG — the API call silently never executes
mcp.setNotificationHandler(schema, async (notification) => {
  await externalApi.sendMessage(chatId, msg)  // Looks right, fails silently
})

// ✅ CORRECT — fire-and-forget ensures execution
mcp.setNotificationHandler(schema, async (notification) => {
  externalApi.sendMessage(chatId, msg)
    .then(() => console.error('sent'))
    .catch((err) => console.error(`failed: ${err}`))
})
```

We spent hours debugging this — permission request notifications arrived at our server (confirmed via logs) but the forwarded Telegram messages never sent. The fix was switching from `await` to `.then()/.catch()`.

### Launching Custom Channels

```bash
claude --dangerously-load-development-channels server:my-channel
```

You'll see a dialog asking to accept the development channel. This is a one-time consent per session.

### Example: Custom Permission Relay

See [`examples/custom-permission-relay/`](examples/custom-permission-relay/) for a complete working example that:

- Receives Telegram messages and forwards to Claude Code
- Implements permission relay (remote tool approval from phone)
- Includes file-based logging for debugging
- Handles verdict parsing with case-insensitive matching

---

## How Permission Relay Works

The permission relay protocol has two parts:

### Outbound (Claude Code → Channel Server)

When Claude needs tool approval, CC sends a notification:

```
method: notifications/claude/channel/permission_request
params:
  request_id: "tbxkq"       # 5 lowercase letters (a-k, m-z — no 'l')
  tool_name: "Bash"          # Tool being requested
  description: "Run tests"   # Human-readable summary
  input_preview: "pytest..." # First ~200 chars of tool args
```

The `request_id` uses only letters that are unambiguous when typed on a phone keyboard — no `l` (looks like `1` or `I`).

### Inbound (Channel Server → Claude Code)

After the user responds, the channel sends a verdict:

```
method: notifications/claude/channel/permission
params:
  request_id: "tbxkq"    # Echo back, lowercased
  behavior: "allow"       # or "deny"
```

**Both dialogs stay open**: The local terminal prompt and the remote Telegram prompt are live simultaneously. Whichever answer arrives first wins. If you answer locally, the remote prompt becomes stale (and vice versa).

---

## References

- [Claude Code Channels Documentation](https://code.claude.com/docs/en/channels)
- [Claude Code Channels Reference](https://code.claude.com/docs/en/channels-reference)
- [Official Telegram Plugin Source](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/telegram)
- [PR #833 — Permission Relay](https://github.com/anthropics/claude-plugins-official/pull/833) (merged March 2026)

---

## License

MIT — see [LICENSE](LICENSE).
