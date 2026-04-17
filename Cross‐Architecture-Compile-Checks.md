Code that compiles on one architecture may fail on another due to incorrect conditional compilation.
For example, a build on Apple Silicon doesn't guarantee success on x86_64, and the reverse also holds.

## Local checks

Install the Linux x86_64 Rust target:

```bash
rustup target add x86_64-unknown-linux-gnu
```

Then run:

```bash
make x64-check
```

This checks three Linux x86_64 configurations:

- Scalar (`x86-64`)
- AVX2 (`x86-64-v3`)
- AVX512 (`x86-64-v4`)

The repository also has a [Supported Architectures](https://github.com/codedeliveryservice/Reckless/blob/main/.github/workflows/architectures.yml) workflow that runs similar checks for all release targets.