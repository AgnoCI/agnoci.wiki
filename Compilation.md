As noted in the [Getting Started](https://github.com/agnoci/agnoci/wiki/Getting-Started) section of the wiki, there are two ways you can go about getting a generated provider pipeline. There are also two ways you can consume the generated pipeline, depending on provider support.

## Ways to generate

### Using the AgnoCI CLI

The AgnoCI CLI assumes that your file has a `pipeline` instance as its default export. It provides some convenience options so you don't have to worry about certain things.

Generate the pipeline, writing the result to stdout:

```
agno generate
```

From here, you can then pipe the output to the provider-specific file.

```
agno generate > .gitlab-ci.yml
```

Typically, providers have specific files they look at when reading your pipeline. _eg: `.gitlab-ci.yml` for Gitlab, `.buildkite/pipeline.yml` for Buildkite.

The CLI tool lets you specify the `--write` argument that will detect which provider you are targetting, and output to the correct file.

```
agno generate --write
```

### Manually generating the pipeline

The `pipeline` instance provides a `.generate()` function that returns the contents of the pipeline. You can use this output how you see fit, either logging to stdout, or writing manually to a file.

## Ways to consume

### Ahead of time compilation

Most providers do not support dynamic generation of the pipeline.

This means that whenever you change your pipeline builder, you need to "compile" out the resulting pipeline.

After running `agno generate --write`, you will end up with a pipeline file.

This resulting file should then be checked into source control, as it needs to be available in the repository for your CI provider to read when creating the build job.

### Just in time compilation

For the providers that **do** support dynamic generation (eg. Buildkite) then you have the option of compiling the remainder of the pipeline as part of the triggered execution.

As an example, for Buildkite:

```bash
agno generate | buildkite-agent pipeline upload
```

You do not need to check anything into source control (other than your pipeline builder) if using JIT compilation.
