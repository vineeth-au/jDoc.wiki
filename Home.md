Look up any JDK class without leaving your shell. Browse members, filter overloads, and diff APIs between Java 17, 21, and 25.

```bash
brew tap toolfoundrylabs/tap
brew install toolfoundrylabs/tap/jdoc      # install
jdoc                                       # open TUI
jdoc String                                # browse String's API
jdoc --diff 17 21 StringBuilder            # what changed between releases
```

**Requirements:** macOS, network access on first lookup of each release. Java is installed for you.

## Where to go next
- [[Getting Started]]
- [[Interactive Browser]]
- [[Command-Line Reference]] How to use direct lookups?
- [[Comparing Releases]] What is and how to use `--diff`, `--new`, `--removal`
- [[Configuration and Cache]]
- [[Troubleshooting]]
- [[Contributing]]