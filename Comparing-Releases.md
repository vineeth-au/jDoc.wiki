# What is and how to use `--diff`, `--new` `--removal`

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


Without a saved release, jDoc looks for literal Maven or Gradle settings in the current directory and its parents. Release settings take priority over JDK toolchains; weaker source/target compatibility settings do not enforce an API level. Build scripts are read, not executed. If no project target is found, jDoc checks `JAVA_HOME`, then the Java runtime jDoc itself runs on. With a Homebrew install, that runtime is Homebrew's `openjdk`, usually the newest release, so outside a project jDoc may show newer docs than your own JDK. Set `JAVA_HOME` or run `jdoc --docVersion <release>` to choose. jDoc chooses the closest supported release no newer than the detected version (for example, Java 22 selects Java 21 docs) and reports the source on stderr.