# rattle-compiler

Builds the compiler of [Rattle](https://github.com/anthropics/rattle) from source on GitHub's standard runners.

- Source: commit [`3237c1496`](https://github.com/anthropics/rattle/commit/3237c1496bb7566637d2bacf51c67d8c984d4e56), unmodified.
- Run it from Actions → Build → Run workflow. It takes several hours. A build that nears the 6-hour limit
  is carried on by the next job.
- The result is the artifact `rattle-compiler`: an x86-64 Linux executable (needs AVX2) and its SHA-256.

Other builds of this commit report the SHA-256 `f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0`.
The log says whether this one is the same.

Unofficial. Not made or endorsed by Anthropic. Apache-2.0, like Rattle.
