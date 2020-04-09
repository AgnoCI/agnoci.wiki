## Creating an Artifact

Artifacts are abstracted into a class for ease of use.

You can create a new artifact by passing _source_ and _destination_ to an instance.

As most providers do not supporting directly uploading folders, you can also set the `directory` flag. If this flag is `true`, the pipeline will transparently `tar` your folder and upload that instead of the raw directory.

```ts
const coverageArtifact = new agnoci.Artifact({
  source: 'coverage',
  destination: 'destination',
  directory: true
})
```

This artifact instance can then be referenced throughout your pipeline.

### Uploading an artifact

This will trigger an upload of a local artifact to your providers specified hosting.

```ts
const step = agnoci.single([
  agnoci.command('npm run coverage'),
  coverageArtifact.upload()
])
```

### Download an artifact

_Note: Only specific providers support download artifacts that have been uploaded in previous steps._

```ts
const step = agnoci.single([
  coverageArtifact.download(),
  agnoci.command('npm run upload-coverage-to-third-party')
])
```
