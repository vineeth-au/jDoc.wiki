Look up any JDK class without leaving your shell. Browse members, filter overloads, and diff APIs between Java 17, 21, and 25.

```bash
brew install toolfoundrylabs/tap/jdoc
jdoc String                      # browse String's API
jdoc --diff 17 21 StringBuilder  # what changed between releases
```

**Requirements:** macOS, network access on first lookup of each release. Java is installed for you.

## Where to go next
- [[Getting Started]] — install, first run, how jDoc picks a release
- [[Interactive Browser]] — modes and keys
- [[Command-Line Reference]] — direct lookups, `-p`, `-m`
- [[Comparing Releases]] — `--diff`, `--new`, `--removal`
- [[Configuration and Cache]]
- [[Troubleshooting]] · [[FAQ]] · [[Contributing]]