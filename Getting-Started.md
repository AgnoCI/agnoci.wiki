# Installation

If you're wanting to use TypeScript to write your pipelines (**highly recommended!**) then you also require a way to execute the resulting code. Either something like `ts-node`, or usage of the AgnoCI CLI tool.

### Installing the CLI

The AgnoCI CLI, while not necessary, is a useful tool to help you get started.

```sh
npm install -g @agnoci/cli
```

The CLI tool providers some useful functionality, such as generating templates you can continue to build on.

If you're looking to use AgnoCI in a project that is not utilising `npm`, you can avoid having to set up a `package.json` by using the CLI tool to temporarily install the required dependencies on-demand.

### Installation of libraries

AgnoCI ships with a core library, and multiple utility libraries, that wrap functionality of other tooling, such as `npm`, `docker` and `awscli`.

For basic usage, only the `@agnoci/core` library is required.

```bash
npm install @agnoci/core --save
```

# Building a pipeline

As we're writing Javascript, we're able to abstract repeated functionality using functions. We can also utilise functions to make things easier to read.

To start, we need to import AgnoCI

```ts
import * as agnoci from '@agnoci/core'
```

Next, we need to create a new pipeline instance

```ts
const pipeline = new agnoci.Pipeline({
  target: agnoci.Target.Buildkite
})
```

### Running tests

Now, we can define a couple of parts for our pipeline

```ts
function runTests (): agnoci.Node {
  return agnoci.command('npm install && npm test')
}
```

After we have this defined, we need to actually add it to our pipeline.

Our instance defines an `append` function, so lets just call that.

```ts
pipeline.append(runTests())
```

Now that our pipeline actually contains something to do, we have two options.

If you want to use the _AgnoCI CLI_ tool, you should set this pipeline as the default variable.

```ts
export default pipeline
```

If you're not wanting to use the CLI tool, or you're doing something slightly more complicated that it doesn't support, we can manually generate the output.

```ts
console.log(pipeline.generate())
```

### Utility libraries

Lets go back to our `runTests` function for a minute. Currently we manually call `npm` to both install dependencies, and to run our tests.

AgnoCI ships with a bunch of libraries that wrap functionality of common tools, such as `npm`, in a type-safe way.

Lets replace our function, and use the `npm` wrapper we have.

```ts
import { npm } from '@agnoci/node'

function runTests (): agnoci.Node {
  const installDependencies = npm.install({ noOptional: true })
  const runTests = npm.test()
}
```

You can see here that we're passing in a `noOptional` flag to our install function. Fully typed.

You may notice that we're not currently returning anything from this function. The `append` function on our pipeline instance only accepts a single `Node`, and we currently have 2.

We provide a wrapper node, called `single`, that allows you to combine multiple commands into a _single_ node.

```js
function runTests (): agnoci.Node {
  const installDependencies = npm.install({ noOptional: true })
  const runTests = npm.test()

  return agnoci.single([
    installDependencies,
    runTests,
    agnoci.command('echo Ran tests!')
  ])
}
```

We can compose a combination of imported, and manually specified commands.

### Deploying

Now that we've run our tests, we may want to deploy to an environment.

Unfortunately, our management team wants people to manually click a button to deploy to both staging and production.

Fortunately, we've already abstracted our deployments into npm commands, so we can just run `npm run deploy:staging` and `npm run deploy:production`.

Lets wrap that deploy command up quickly:

```ts
function deploy (env: string): Node {
  return npm.run({
    script: `deploy:${env}`
  })
}
```

Now, we need to actually call this function, in addition to adding our block steps

```ts
// Deploy to staging
pipeline.append(agnoci.manual({ description: 'Deploy to staging' }))
pipeline.append(deploy('staging'))

// Deploy to production
pipeline.append(agnoci.manual({ description: 'Deploy to production' }))
pipeline.append(deploy('production'))
```

### Restricting branches

Something you may notice here is that we currently run everything here on all branches. Let's assume that only our master branch should ever be deployed to staging.

AgnoCI allows you to restrict the branches that commands will run on. We have a couple of ways to set this up.

**Per-command restrictions**

```ts
function deploy (env: string): Node {
  return npm.run({
    script: `deploy:${env}`
  }, {
    branches: [ 'master' ]
  })
}
```

Here, we've updated our `npm.run` command to only ever execute on `master`. This is useful when there's specific things you want to do on specific branches, such as deploying feature branches to a test environment.

If, for example, we wanted to deploy to staging on every branch, but only to production on `master`, we would need to split our `deploy` function up into `deployStaging`, and `deployProduction`, duplicating logic.

**Stopping execution when we're on the wrong branch**

One potentially solution for the above problem is to use our `stopUnlessBranch` node type.

This will ensure that everything that is appended after this has those branch restrictions.

```ts
// Deploy to staging
pipeline.append(agnoci.manual({ description: 'Deploy to staging' }))
pipeline.append(deploy('staging'))

// Ensure we only ever deploy to production on master
pipeline.append(agnoci.stopUnlessBranch('master'))

// Deploy to production
pipeline.append(agnoci.manual({ description: 'Deploy to production' }))
pipeline.append(deploy('production'))
```

This prevents us from having to touch our `deploy()` function.
