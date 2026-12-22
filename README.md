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
- We quote the median of every build that finished that day, on GitHub at least five for each app. Of an even number there are two in the middle, then we take the one that is worse for XenoBox.
- One build has no time: [Ice Cubes, build 24](https://github.com/xenobox-dev/ios-build-benchmark/actions/runs/50979827992/job/157385008833) on XenoBox. The download of the app's source broke off after 20 seconds, before anything was built.
- The time is the whole job, as GitHub shows it on the run page. Waiting for a machine is not in it. When a service had no machine for a build, we asked for it again.

The first step of every job prints the chip, vCPU, memory and free disk of its machine. XenoBox gives a job an M4 or an M5 Pro, so we quote the two apart.

## The builds after the first one

Most builds of a real project are not the first one. Three forks answer how long those take: each builds the last six commits of its app that changed Swift code, one after the other, as if they had been pushed one by one.

- [Hackers](https://github.com/xenobox-dev/benchmark-hackers/actions)
- [Ice Cubes](https://github.com/xenobox-dev/benchmark-ice-cubes/actions)
- [Wikipedia](https://github.com/xenobox-dev/benchmark-wikipedia/actions)

On GitHub they use a [cache step made for Xcode](https://github.com/irgaly/xcode-cache). XenoBox keeps the files of the last build by itself, so there is no step to add.

## What is different

The machines. GitHub, XenoBox and other services give a job a different chip, vCPU and memory, and ask a different price per minute. That is why we compare the time and the cost of a build, not only the price per minute.

## Run it yourself

Fork this repository, open Actions, choose Benchmark, and enter a `runs-on` label such as `macos-latest` or `xenobox-macos-latest`.
