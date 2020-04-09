# Buildkite

Currently all abstractions are supported by the Buildkite provider.

# Gitlab

Gitlab steps do not support downloading artifacts that have been uploaded.

# Bash

The bash provider is slightly special, as it's not a proper CI runner.

There are a number of things that should be noted when using this provider:
  - All steps are run sequentially, parallel steps are not run in parallel.
  - Block steps are ignored*
  - Environment variables assume that `cwd` is a valid git repository.
  - Artifact uploading & downloading is completely ignored, as everything is local.

* Block steps may be supported in the future, see issue #14
