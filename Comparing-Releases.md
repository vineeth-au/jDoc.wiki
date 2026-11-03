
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