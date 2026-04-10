# my-op-plugins

Private workspace for custom OpenClaw plugins.

Each subfolder is a standalone third-party plugin that can be installed into any OpenClaw gateway.

## Plugins

| Plugin | Command | Description |
|---|---|---|
| [auth-codex](./auth-codex/) | `/auth-codex` | Sign in to OpenAI Codex via OAuth |

---

## How to create a new plugin

### 1. Create the folder

```bash
mkdir my-op-plugins/<plugin-name>
cd my-op-plugins/<plugin-name>
```

### 2. Create `package.json`

```json
{
  "name": "@my-op-plugins/<plugin-name>",
  "version": "1.0.0",
  "type": "module",
  "openclaw": {
    "extensions": ["./index.ts"],
    "compat": {
      "pluginApi": ">=2026.3.24-beta.2",
      "minGatewayVersion": "2026.3.24-beta.2"
    }
  },
  "devDependencies": {
    "openclaw": "*"
  }
}
```

### 3. Create `openclaw.plugin.json`

```json
{
  "id": "<plugin-name>",
  "name": "My Plugin",
  "description": "What this plugin does.",
  "configSchema": {
    "type": "object",
    "additionalProperties": false,
    "properties": {}
  }
}
```

### 4. Create `index.ts`

```typescript
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";

export default definePluginEntry({
  id: "<plugin-name>",
  name: "My Plugin",
  description: "What this plugin does.",
  register(api) {

    // Register a slash command
    api.registerCommand({
      name: "<plugin-name>",
      description: "Short description shown in /help",
      acceptsArgs: true,
      requireAuth: true,
      handler: async (ctx) => {
        const args = ctx.args?.trim() ?? "";
        return { text: `Hello from my plugin! Args: ${args}` };
      },
    });

  },
});
```

### 5. Install dependencies and typecheck

```bash
npm install
# Typecheck using tsgo from the repo root:
../../node_modules/.bin/tsgo --noEmit --strict --moduleResolution bundler \
  --module esnext --target esnext --skipLibCheck --ignoreConfig index.ts
```

### 6. Test locally

```bash
openclaw plugins install /path/to/my-op-plugins/<plugin-name>
# Restart gateway, then use the command in chat
```

---

## Plugin SDK quick reference

All imports go through `openclaw/plugin-sdk/*`. Common subpaths:

| Import | Use |
|---|---|
| `openclaw/plugin-sdk/plugin-entry` | `definePluginEntry` — required entry point |
| `openclaw/plugin-sdk/core` | `OpenClawPluginApi`, `OpenClawPluginCommandDefinition` types |

### Plugin API methods

| Method | What it does |
|---|---|
| `api.registerCommand(def)` | Register a `/command` that bypasses the AI |
| `api.registerTool(tool)` | Register an agent tool the AI can call |
| `api.registerHook(event, handler)` | Listen to gateway events |
| `api.on(hookName, handler)` | Typed hook listener |
| `api.registerService(service)` | Register a background service |

### Command handler context (`ctx`)

| Field | Type | Description |
|---|---|---|
| `ctx.args` | `string?` | Raw arguments after the command name |
| `ctx.channel` | `string` | Channel (e.g. "telegram", "discord") |
| `ctx.isAuthorizedSender` | `boolean` | Whether sender is on the allowlist |
| `ctx.sessionKey` | `string?` | Stable conversation identifier |
| `ctx.config` | `OpenClawConfig` | Current gateway config |
| `ctx.requestConversationBinding()` | function | Bind conversation so plain messages route to the plugin |
| `ctx.detachConversationBinding()` | function | Release the binding |

### Hook names

Common hooks for `api.on(hookName, handler)`:

| Hook | Fires when | Return to intercept |
|---|---|---|
| `before_dispatch` | Any message before AI dispatch | `{ handled: true, text: "reply" }` |
| `message_received` | Message received (observe only) | — |
| `message_sending` | Bot is about to send a message | `{ content: "override" }` |
| `gateway_start` | Gateway starts | — |
| `gateway_stop` | Gateway stops | — |

---

## Distribution

See [EXPORT.md](./EXPORT.md) for how to package and send plugins to users.
