AgnoCI provides abstractions over a number of common pipeline operators.

## Types

_The below code examples are missing the relevant `pipeline.append(x)` calls for brevity._

### Command

The command node is exactly what it sounds like. It runs a command.

```ts
const command = agnoci.command('echo Hello World')
```

### Manual

The manual node blocks a pipeline until somebody manually approves continuation, usually through the providers UI.

```ts
const manual = agnoci.manual()

const manual2 = agnoci.manual({
  description: 'Unblock to deploy to production'
})
```

### Wait

The wait node will ensure all prior nodes have been executed before all nodes specified after this node are started.

Usually, inserting this node manually into your pipeline is unncessary, as providers are built to insert `Wait`s between each step. If you want to run multiple commands at the same time, see the **Parallel** node type.

```ts
const wait = agnoci.wait()
```

### Parallel

By default, each step will ensure all previous steps have been executed before starting.

If you wish to run multiple commands at the same time, you can pass them to a **Parallel** node.

```ts
const command1 = agnoci.command('echo 1')
const command2 = agnoci.command('echo 2')

const parallel = agnoci.parallel([
  command1,
  command2
])
```

### Single

While composing commands for use, you may wish to ensure multiple commands run in the same step.

The **Single** node will concatenate all child commands together, and ensure ***most*** node options are hoisted to the parent node.

```ts
const command1 = agnoci.command('npm install')
const command2 = agnoci.command('npm run deploy:staging')

// Having these are separate commands would mean they
// could potentially run on different CI nodes, and
// our installed dependencies would be unavailable.
// Instead, we combine these into a single step.
const single = agnoci.single([ command1, command2 ])

// This new node isa command step that is essentially:
// `npm install && npm run deploy:staging`
```

### StopUnlessBranch

Pipelines usually have different behaviours depending on what branch is being built.

As an example, we may wish to only run the full pipeline for `master`, but still want to run our first few steps for checking dependencies and running tests.

This node ensures all following nodes have the equivalent ***Branch Restriction*** set.

```ts
const command = agnoci.command('echo This command runs on all branches')
const stopUnlessBranch = agnoci.stopUnlessBranch('master')
const command1 = agnoci.command('echo This command only runs on the master branch')
```

### GlobalEnvironment

There may be cases where you wish to specify specific environment variables for every step, such as the _Project Name_ of a specific _Runtime Version_.

This step will merge the object specified with the provided environment options specified through node options.

```ts
const env = agnoci.globalEnvironment({
  testVariable: 'world'
})

const command = agnoci.command('echo Hello ${testVariable}')

const command1 = agnoci.command('echo Hello ${testVariable}', {
  env: {
    testVariable: 'mars' // override
  }
})
```

## Node Options

You're able to configure nodes with a variety of options that are supported across all providers.

### Description

The _description_ is used as step names in most providers. For providers that do not support specific step names, this value is ignored.

```ts
const options: agnoci.NodeOpts = {
  description: 'Run Tests'
}

const command = agnoci.command('npm test', options)
```

### Environment

The _env_ key allows you to set per-step environment variables.

These values can either be static strings, or references to provider-specific environment resolvers.

```ts
const command = agnoci.command('I live on ${planet}', {
  env: 'earth'
})

const command1 = agnoci.command('The current git commit sha is: ${sha}', {
  env: agnoci.env.commit()
})
```

### Branch Restrictions

You may wish to only run certain commands on certain branches.

You're able to limit execution of a node to specific branches by setting the _branches_ option.

```ts
const command = agnoci.command('npm run deploy:production', {
  branches: [ 'master' ]
})
```
