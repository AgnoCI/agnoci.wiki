# Visitor Hooks

AgnoCI supports the concept of hooks. This allows you to build a function that gets executed when nodes are added to your pipeline.

This allows you to abstract specific patterns, such as providing functionality or ensuring consistency across other nodes.

### Example

The best example for a visitor hook is activating a language version manager.

The following hook does the following:
  - Ensures the node we are adding is a `command` node.
    - We need to check this as our hooks get run on **all** node additions.
  - Checks if the command tries to use one of the following: `node`, `npm`, `npx`, `yarn`.
  - If so, we then prepend the relevant `nvm install` command in front of it.

```ts
import * as agnoci from '@agnoci/core'

const usesNodeRegex = /(?:node|npm|npx|yarn)/

export function useHook (version: string): agnoci.VisitorHook {
  return (node: agnoci.Node): agnoci.VisitorHookResult => {
    if (!agnoci.isCommandNode(node)) return node
    if (!usesNodeRegex.test(node.args.command)) return node

    // Prepend our nvm command
    node.args.command = `nvm install ${version} && ${node.args.command}`

    return node
  }
}
```

Now that we have our hook, we can utilise it.

```ts
import { useHook } from './hook'

const pipeline = new Pipeline({
  target: Target.Buildkite
})

pipeline.addVisitorHook(useHook('v12.1.1'))

pipeline.append(agnoci.command('node --version'))
```


The resulting command will be rewritten, and end up being:

```bash
nvm install v12.1.1 && node --version
```
