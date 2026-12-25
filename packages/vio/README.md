# @elicondigital/vio

An AI-agent-first frontend framework. Components are plain data, state is immutable, and agents can see and operate a running app without selectors or screenshots.

```bash
npm install @elicondigital/vio
```

```ts
import { createApp, defineComponent } from '@elicondigital/vio'

const App = defineComponent({
  name: 'App',
  state: { count: 0 },
  render(state, ctx) {
    return {
      tag: 'button',
      props: { onClick: () => ctx.setState({ count: (state.count as number) + 1 }) },
      children: [`Count: ${state.count}`]
    }
  }
})

createApp({ root: '#app', routes: [{ path: '/', component: App }] }).mount()
```

`AGENTS.md` in this package is the short contract for AI agents. For CLI and MCP access to a running app, see [`@elicondigital/vio-devtools`](https://www.npmjs.com/package/@elicondigital/vio-devtools).

[Documentation](http://vio.elicon.io) · [Source and full README](https://github.com/elicondigital/vio)

## Moving from `@atrotos/vio` 2.0.0

This package replaces `@atrotos/vio`. Besides the name, 3.0.0 has breaking changes:

- Store state is frozen by default, so mutating it throws. Opt out with `freeze: false` in the store config.
- Component instance IDs are path-based, for example `App/List/Item[3]`.
- Invalid batch operations throw.
- Navigating between routes that use the same component keeps its state instead of remounting it.
- Unsafe tags and props, such as `<script>`, `innerHTML` and `javascript:` URLs, are dropped.

MIT
