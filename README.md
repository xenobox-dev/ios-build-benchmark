# iOS build benchmark

How long the same iOS app takes to build on a GitHub-hosted Mac runner and on XenoBox.

[One workflow](.github/workflows/benchmark.yml) builds [Ice Cubes](https://github.com/Dimillian/IceCubesApp/tree/b2db3033fbf67a97b54d25d6dac2df8a029b26b1), an open source iOS app, five times on the runner you pick. Every build starts from nothing: no cache, no sticky disk, no files from an earlier build. The commit (b2db303), the Xcode version (26.6) and the commands are the same on every runner.

Each run prints the chip, vCPU and memory of its machine in the first step. The time we quote is the whole job, as GitHub shows it on the run page, and the median of the five builds.

## Run it yourself

Fork this repository, open Actions, choose Benchmark, and enter a `runs-on` label such as `macos-latest` or `xenobox-macos-latest`.
