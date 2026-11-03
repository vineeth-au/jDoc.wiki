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

## Browse from home

Run `jdoc` in an interactive terminal. Home starts in search mode with two-segment `java.*` groups such as `java.awt` and `java.util`. Type `String` to find a class, select a result with Up/Down, and open it with Enter or Right Arrow. A class page is downloaded when needed. On the first use of a release, jDoc also downloads its type and package indexes.

**Tab on home** switches between `java.* only` and `all packages` (including `javax.*`, `org.*`, and `com.sun.*`). It updates both the grouped home view and search without clearing your query. This scope lasts for the current session; it is separate from saved package visibility preferences.

Home search includes packages and top-level types in the selected scope. Exact type names rank first, then names beginning with a matching component, then names containing one. Within a rank, results sort by package and type name. For example, `List` finds `java.awt.List` and `java.util.List` before `ListIterator` and `ArrayList`. It does not match `ListeningConnector` or `TextListener`; `ConcurrentSkipListMap` *does* match its `List` name component. This is name search, not a search for classes implementing `List`. Nested types do not appear in home search, but you can reach them through a package or a direct lookup.

Opening a package lists its immediate subpackages and types declared directly in it. Search within a package includes classes in descendant packages, while the unfiltered list shows only immediate children. For example, collapse a home `java.*` group to `java`, open it, and type `List` to find `java.util.List`. Opening a package starts a fresh search even if search was off at the parent. After Escape, typing a name within a package starts search again; use `/` when the first character would be interpreted as a command.

### Navigation keys

| Key | Action |
| --- | --- |
| Up/Down, Page Up/Page Down | Move through the current list |
| Enter, Right Arrow, `d` | Open the selected result (`d` works outside search mode) |
| Left Arrow, `c` | Collapse or go up one level (`c` works outside list search, and in detail) |
| Escape | Clear the current search and leave search mode; otherwise do nothing |
| `/` | Start search explicitly |
| Backspace | Edit an active search |
| `h` | Return to grouped home outside list search, or from detail |
| `q` | Quit outside list search, or from detail |
| Tab on home | Toggle `java.* only` / `all packages`, even during search |

Left Arrow follows the hierarchy: member detail → selected member → class selected in its package → home with the package selected. From a class search result on home, Left Arrow enters its containing package with that class selected. Returning from a home search does not restore the old query. Inside an expanded overload group, Left Arrow first collapses the group.

### Hide packages

In the package browser, press Escape to leave search, then `p` to open the visibility manager. Space or Enter toggles the selected package. It lists hidden packages so you can show them again. Hiding `java.util` also hides `java.util.concurrent`, but not `java.utility`; show an ancestor before trying to show one of its descendants. Hidden packages are omitted from browsing, home search, recents, and bookmarks. Direct commands such as `jdoc java.util.List` still work. Visibility preferences persist across releases in `JDOC_CACHE`, unlike the session-only home Tab scope.

## Browse a class

Opening a class shows its members in five tabs: Methods, Constructors, Fields, Enum Constants, and Nested Types. Outside search mode, use Tab or `1`–`5` to switch; each tab remembers its query and selection. The unfiltered Methods tab starts with **Class description**. Open it with Enter, Right Arrow, or `d` to read the complete description. A methodless type may initially open the Constructors tab; switch to Methods to select its description.

Methods and constructors with the same name are grouped in Javadoc summary order. Right Arrow expands an overload group and then opens a selected overload; Left Arrow collapses an expanded group before moving up. Inherited methods are initially collapsed: leave search mode and press `i` in the Methods tab to show them. Methods inherited from `java.lang.Object` are hidden.

Search a member list with `/` and type a signature fragment or combine filters:

| Filter | Meaning |
| --- | --- |
| `:static` | Static members |
| `:since 21` | Members with a known `@since` of 21 or later |
| `:deprecated` | Deprecated members |
| `#2` | Two parameters |
| `->String` | Return type `String` |
| `repl` | Signature contains `repl` |

For example, `/:static #2` combines the two constraints. Filters are applied before overloads are grouped. Unknown operators produce an error. Escape clears the current filter; Tab and `1`–`5` switch tabs only outside search mode.

### Documentation and quick actions

Member details preserve paragraphs, code examples, lists, and links and show available `Since`, `Deprecated`, and `Preview` labels. An inherited member may need its declaring type's page to show full details; if that page is unavailable offline, jDoc still identifies the declaring type.

In a detail view, press `o` to open the source URL in the macOS browser, `y` to copy the signature, `m` to copy an import, or `s` to toggle a bookmark for the class. Press `b` outside member search or in detail to open bookmarks. In the **package browser's command mode**, `r` opens recent classes; `r` is not a member-detail shortcut. Recents contain up to 20 classes. Bookmarks and recents are saved per documentation release in `JDOC_CACHE`.

## Command-line lookups

Give a class name for a direct lookup. Short names work when unambiguous; fully qualified names distinguish collisions such as `java.awt.List` and `java.util.List`. Without an interactive terminal, supply a class name for plain-text output.

| Command | Result |
| --- | --- |
| `jdoc String` | Browse `String` methods |
| `jdoc Exception` | See its class description and constructors |
| `jdoc String -repeat` | Read a named method |
| `jdoc String -valueOf` | Read the first matching overload in Javadoc summary order |
| `jdoc String valueOf -p char-array,int,int` | Match a specific parameter list (`char-array` means `char[]`) |
| `jdoc String valueOf -p 3` | Filter named overloads by parameter **count** |
| `jdoc String -p 1` | List declared methods with one parameter |
| `jdoc ArrayList -p 1 -i` | Include inherited methods in an arity listing |
| `jdoc ArrayList -stream` | Read an inherited method and its declaring type |
| `jdoc Integer.MAX_VALUE` | Read a field |
| `jdoc TimeUnit.SECONDS` | Read an enum constant |
| `jdoc Map Entry` | Read a nested type |
| `jdoc -m computeIfAbsent` | Find types documenting that method |

`--params` is an alias for `-p`. Parameter types require a method name; put `-p` last when using comma-separated types with spaces. A number after `-p` is a parameter count, never an overload position. Named lookups include inherited methods automatically; arity-only listings include them only with `-i`. Reverse method search (`-m`) downloads the larger member index on first use.

## Releases, comparisons, and cache

| Command | Result |
| --- | --- |
| `jdoc --versions` | Show supported releases and cache status |
| `jdoc --docVersion 21` | Save Java 21 as the default documentation release |
| `jdoc --docVersion 21 java.util.List -getFirst` | Use Java 21 for this lookup only |
| `jdoc --diff 17 21 StringBuilder` | Compare effective APIs across releases |
| `jdoc --diff 21 25 StringTemplate` | See a Java 21 Preview type absent in Java 25 |
| `jdoc --new 21` | List APIs introduced in Java 21 |
| `jdoc --removal 25` | List APIs flagged for removal as of Java 25 |
| `jdoc --version` | Show the jDoc application version |

### Choosing a release

Without a saved release, jDoc looks for literal Maven or Gradle settings in the current directory and its parents. Release settings take priority over JDK toolchains; weaker source/target compatibility settings do not enforce an API level. Build scripts are read, not executed. If no project target is found, jDoc checks `JAVA_HOME`, then the Java runtime jDoc itself runs on. With a Homebrew install, that runtime is Homebrew's `openjdk`, usually the newest release, so outside a project jDoc may show newer docs than your own JDK. Set `JAVA_HOME` or run `jdoc --docVersion <release>` to choose. jDoc chooses the closest supported release no newer than the detected version (for example, Java 22 selects Java 21 docs) and reports the source on stderr.

### Cache and offline use

Class pages and indexes are cached by release. Previously cached lookups work offline; missing pages require network access. Older-schema cached pages can be shown offline with an incompleteness notice, but a complete version diff needs current pages for both releases. When a class or member lookup fails, jDoc checks *other cached releases*; if the cache cannot establish availability, it reports that uncertainty rather than declaring the API absent. `--new` and `--removal` cache release summary pages after first use; removal reports are snapshots of APIs flagged for removal in that release, not just newly deprecated APIs. Preview, deprecation, and for-removal are distinct statuses.

jDoc stores its cache, bookmarks, recents, and saved release in `~/Library/Caches/jDoc`. Set `JDOC_CACHE` to use a different directory. Set `NO_COLOR=1` to disable color; piped output is plain text. jDoc searches JDK documentation, not project dependencies.

## Troubleshooting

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
