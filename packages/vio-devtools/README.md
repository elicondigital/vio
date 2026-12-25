# @elicondigital/vio-devtools

CLI and MCP server that let AI agents inspect and control a running [Vio](https://www.npmjs.com/package/@elicondigital/vio) app.

```bash
npm install @elicondigital/vio-devtools
```

Connect your app in the browser:

```ts
import { connectDevtools } from '@elicondigital/vio-devtools/client'

connectDevtools(app)
```

Then use the CLI:

```bash
npx vio serve
npx vio status
npx vio see
npx vio act button:Add click
```

Or add the MCP server to your client's config:

```json
{
  "mcpServers": {
    "vio-devtools": {
      "command": "node",
      "args": ["./node_modules/@elicondigital/vio-devtools/dist/cli.js"]
    }
  }
}
```

This package replaces `@atrotos/vio-devtools`. The MCP tool names changed in 0.2.0; the current list is in the [full README](https://github.com/elicondigital/vio#devtools-mcp).

MIT
