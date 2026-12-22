# iOS build benchmark

How long the same iOS apps take to build on a GitHub-hosted Mac runner and on XenoBox.

[One workflow](.github/workflows/benchmark.yml) builds three open source apps on the runner you pick:

| App | Lines of code | Version |
|---|---|---|
| [Hackers](https://github.com/weiran/Hackers/tree/5e0a31795fe2753a467806e5292b1b36e7b0f783) | 11,762 | 5.3.2 |
| [Ice Cubes](https://github.com/Dimillian/IceCubesApp/tree/b2db3033fbf67a97b54d25d6dac2df8a029b26b1) | 37,062 | commit b2db303 |
| [Wikipedia](https://github.com/wikimedia/wikipedia-ios/tree/1da893434059b61082398400b060b50c16d2f1c9) | 169,003 | release of October 13, 2026 |

Lines of code are counted without tests, comments, blank lines and packages.

## What is the same on every runner

- The commit of the app, the Xcode version (26.6) and the commands.
- Every build starts from nothing: no cache, no sticky disk, no files from an earlier build.
- Every app is built at least five times. We quote the median.
- The time is the whole job, as GitHub shows it on the run page. Waiting for a machine is not in it.

The first step of every job prints the chip, vCPU, memory and free disk of its machine. XenoBox gives a job an M4 or an M5 Pro, so we quote the two apart.

## What is different

The machines. GitHub, XenoBox and other services give a job a different chip, vCPU and memory, and ask a different price per minute. That is why we compare the time and the cost of a build, not only the price per minute.

## Run it yourself

Fork this repository, open Actions, choose Benchmark, and enter a `runs-on` label such as `macos-latest` or `xenobox-macos-latest`.
