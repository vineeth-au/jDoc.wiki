| Problem | What to do |
| --- | --- |
| `jdoc: command not found` | Open a new terminal, or check that Homebrew's `bin` directory is on your `PATH` (`brew doctor`). |
| `Could not load the Java 21 class index` | The first lookup of a release needs network access. Connect and try again. |
| `Cannot determine availability for Java 21, 25` | jDoc only checks releases you have cached. Run the lookup once with `--docVersion 21` to cache that release. |
| A member isn't found, such as `jdoc HashMap -stream` | The type may not declare or inherit it. Run `jdoc -m stream` to see which types do. |
| Wrong documentation release | jDoc prints why it chose a release. Override with `--docVersion <release>`; a saved release applies everywhere. |
| Strange errors after an update | Clear the cache: `rm -rf ~/Library/Caches/jDoc`. Pages are downloaded again as needed. |
| `o`, `y`, or `m` doesn't work | These use macOS's `open` and `pbcopy` commands. |

Found a bug? [Open an issue](https://github.com/vineeth-au/jDoc/issues) with the command you ran, its output, and `jdoc --version`.