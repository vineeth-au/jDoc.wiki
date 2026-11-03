# How to use direct lookups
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