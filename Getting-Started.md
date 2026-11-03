jDoc reads official Java SE 17, 21, and 25 API documentation in your macOS terminal. It shows the documentation for the Java version your project uses, which can differ from the Java installed on your machine. Run `jdoc --help` for the command-line synopsis.

## Install, update, and uninstall

```sh
brew tap toolfoundrylabs/tap
brew install toolfoundrylabs/tap/jdoc      # install
brew upgrade jdoc                          # update
jdoc String                                # browse String's API
jdoc --diff 17 21 StringBuilder            # what changed between releases
```

Homebrew installs the Java runtime jDoc needs, so you don't need to install Java yourself. jDoc doesn't change your `JAVA_HOME` or the Java your projects use.

To uninstall, run `brew uninstall jdoc`. Homebrew doesn't remove jDoc's cache, bookmarks, or saved release. Delete them with `rm -rf ~/Library/Caches/jDoc` (or your `JDOC_CACHE` directory).

## Your first run

1. **Run `jdoc String`.** jDoc needs network access the first time: it downloads the class index for the release, then the `String` page. After that, cached pages work offline.
2. **Check which release it picked.** jDoc prints the release and why it chose it, for example `pom.xml (maven.compiler.release) targets Java 17`. Run it inside a project to get that project's Java version. See [Choosing a release](#choosing-a-release) for the full rules.
3. **Choose a default if you want one.** Run `jdoc --docVersion 21` to always use Java 21 docs, or `jdoc --versions` to see what's available and cached.