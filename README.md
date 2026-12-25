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
- No build is left out. All 15 builds of the [`macos-latest` run](https://github.com/xenobox-dev/ios-build-benchmark/actions/runs/51791101195) and all 36 builds of the [`xenobox-macos-latest` run](https://github.com/xenobox-dev/ios-build-benchmark/actions/runs/51797705568) finished.
- The time is the whole job, as GitHub shows it on the run page. Waiting for a machine is not in it. When a service had no machine for a build, we asked for it again.

The first step of every job prints the chip, vCPU, memory and free disk of its machine. XenoBox gives a job an M4 or an M5 Pro, so we quote the two apart.

## Results of December 25, 2026, without a cache

| App | Runner | Chip | Builds | Median | Range |
|---|---|---|---|---|---|
| Hackers | `macos-latest` | M1 | 5 | [2:45](https://github.com/xenobox-dev/ios-build-benchmark/actions/runs/51791101195/job/160196682706) (165 s) | 2:31 to 3:19 |
| Hackers | `xenobox-macos-latest` | M4 | 10 | [0:55](https://github.com/xenobox-dev/ios-build-benchmark/actions/runs/51797705568/job/160133466210) (55 s) | 0:54 to 1:00 |
| Hackers | `xenobox-macos-latest` | M5 Pro | 2 | [0:55](https://github.com/xenobox-dev/ios-build-benchmark/actions/runs/51797705568/job/160133472126) (55 s) | 0:49 to 0:55 |
| Ice Cubes | `macos-latest` | M1 | 5 | [8:54](https://github.com/xenobox-dev/ios-build-benchmark/actions/runs/51791101195/job/160196682691) (534 s) | 6:50 to 10:51 |
| Ice Cubes | `xenobox-macos-latest` | M4 | 8 | [2:46](https://github.com/xenobox-dev/ios-build-benchmark/actions/runs/51797705568/job/160133470745) (166 s) | 2:39 to 3:18 |
| Ice Cubes | `xenobox-macos-latest` | M5 Pro | 4 | [2:37](https://github.com/xenobox-dev/ios-build-benchmark/actions/runs/51797705568/job/160133468438) (157 s) | 2:20 to 2:38 |
| Wikipedia | `macos-latest` | M1 | 5 | [8:45](https://github.com/xenobox-dev/ios-build-benchmark/actions/runs/51791101195/job/160196682766) (525 s) | 8:12 to 10:30 |
| Wikipedia | `xenobox-macos-latest` | M4 | 11 | [3:07](https://github.com/xenobox-dev/ios-build-benchmark/actions/runs/51797705568/job/160133472223) (187 s) | 3:02 to 3:13 |
| Wikipedia | `xenobox-macos-latest` | M5 Pro | 1 | [3:07](https://github.com/xenobox-dev/ios-build-benchmark/actions/runs/51797705568/job/160133468364) (187 s) | one build only |

Each median links to the build it comes from. The M5 Pro got few builds that day: two of Hackers, four of Ice Cubes and one of Wikipedia.

[Every build](results/2026-12-25.csv) is listed with its time, machine and link.

## The builds after the first one

Most builds of a real project are not the first one. Three forks answer how long those take: each builds the last six commits of its app that changed Swift code, one after the other, as if they had been pushed one by one.

- [Hackers](https://github.com/xenobox-dev/benchmark-hackers/actions)
- [Ice Cubes](https://github.com/xenobox-dev/benchmark-ice-cubes/actions)
- [Wikipedia](https://github.com/xenobox-dev/benchmark-wikipedia/actions)

These builds reuse files, so none of them is in the results above.

On GitHub they use a [cache step made for Xcode](https://github.com/irgaly/xcode-cache). XenoBox keeps the files of the last build by itself, so there is no step to add.

## What is different

The machines. GitHub, XenoBox and other services give a job a different chip, vCPU and memory, and ask a different price per minute. The macOS version differs too: on December 25 it was 26.7.3 on `macos-latest` and 27.2.1 on `xenobox-macos-latest`. That is why we compare the time and the cost of a build, not only the price per minute.

## Run it yourself

Fork this repository, open Actions, choose Benchmark, and enter a `runs-on` label such as `macos-latest` or `xenobox-macos-latest`.
