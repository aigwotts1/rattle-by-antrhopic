# Hello, Rattle!

Our first Rattle program prints a greeting. The source uses Rattle's Rust dialect, a friendly place to start exploring the language.

## Running it

Rattle is a research preview that currently targets x86-64 Linux. Its compiler must be built from source, which the upstream instructions say requires 32 GiB RAM and four to six hours on 12 cores. A macOS machine needs access to a suitable x86-64 Linux environment (such as a remote machine or VM).

1. Follow [Anthropic's compiler setup instructions](https://github.com/anthropics/rattle/tree/main/rattle#getting-started).
2. Configure this project as an external Bazel module following [Rattle's outside-workspace example](https://github.com/anthropics/rattle/tree/main/rattle/tests/outside).
3. From this directory, run `bazel run //:hello`.

The Bazel module configuration and compiler are not included yet, so the command requires the setup above. The example has not been compiled or verified in Rattle. See the [language guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) for contracts and proofs.
