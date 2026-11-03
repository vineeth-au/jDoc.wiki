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