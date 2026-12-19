# @teraa/agents

An agent framework built on Teraa. It boots a sandbox (a `Computer`) loaded with resident apps, turns their exports into tools, and runs single agents or multi-agent crews against any LLM provider.

Experimental and frozen: bug and security fixes only. It isn't published to npm; releases ship the sandbox only. Use it from a clone of the [Teraa repo](https://github.com/Spyder15/teraa), where it is a workspace package:

```json
{ "dependencies": { "@teraa/agents": "workspace:*" } }
```

```ts
import { runAgent } from "@teraa/agents";

const result = await runAgent({
  apps: "apps/filesystem",
  task: "write a file called hello.txt with the text 'hi', then read it back",
});
```

## Docs

- [Building with `@teraa/agents`](https://github.com/Spyder15/teraa/blob/main/docs/berth-agents-guide.md): the guide
- [Agents reference](https://github.com/Spyder15/teraa/blob/main/docs/agents-reference.md): the full API
- [Examples](./examples/README.md)
- [Why it's frozen](https://github.com/Spyder15/teraa/blob/main/CONTRIBUTING.md#the-agents-packages-are-frozen)
