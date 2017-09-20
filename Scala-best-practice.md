# Scala Guide & Code Convention
Base on some open Scala guides, our experience, and preferences. It's not strong rules, it's only our point of view.
Do not follow advice blindly!
## <a name='TOC'>Contents</a>
1. [Introduction](#introduction)
2. [Syntactic Style](#syntactic)
## <a name='introduction'>Introduction</a>
Sometimes absending of culture in development become the reason of crash. We try to create the rules to minimizy it, base on the open Scala guides, commonly used best practices, our expierence and preferences.
Taken for the base:

1. [Databricks Scala Guide](https://github.com/databricks/scala-style-guide)
2. [Scala Best Practices](https://github.com/alexandru/scala-best-practices)
3. [Official Style Guide](https://docs.scala-lang.org/style/)
## <a name='syntactic'>Syntactic Style</a>
* [Naming Convention](#naming)
* [Variable Naming Convention](#variable-naming)
* [Rule of 30](#rule_of_30)
* [Class length](#class_length)
### <a name='naming'>Naming Convention</a>

We mostly follow Java's and Scala's standard naming conventions.

- Classes, traits, objects should follow Java class convention, i.e. PascalCase style.
  ```scala
  class ClusterManager

  trait Expression
  ```

- Packages should follow Java package naming conventions, i.e. all-lowercase ASCII letters.
  ```scala
  package com.databricks.resourcemanager
  ```

- Methods/functions should be named in camelCase style.

- Constants should be all PascalCase and be put in a companion object.
  ```scala
  object Configuration {
    val DefaultPort = 10000
  }
  ```

- Enums should be PascalCase.

- Annotations should also follow Java convention, i.e. PascalCase. Note that this differs from Scala's official guide.
  ```scala
  final class MyAnnotation extends StaticAnnotation
  ```
### <a name='variable-naming'>Variable Naming Convention</a>

- Variables should be named in camelCase style and should have self-evident names.
  ```scala
  val serverPort = 1000
  val clientPort = 2000
  ```

- It is OK to use one-character variable names in small, localized scope. For example, "i" is commonly used as the loop index for a small loop body (e.g. 10 lines of code). However, do NOT use "l" (as in Larry) as the identifier, because it is difficult to differentiate "l" from "1", "|", and "I".

### <a name='rule_of_30'>Rule of 30</a>

"If an element consists of more than 30 subelements, it is highly probable that there is a serious problem" - [Refactoring in Large Software Projects](http://www.amazon.com/Refactoring-Large-Software-Projects-Restructurings/dp/0470858923).

In general:

- A method should contain less than 30 lines of code.
- A class should contain less than 30 methods.

### <a name='class_length'>Class length</a>

If the length of a class consists of more than 500 lines, it must be refactored to different classes. If you have this case probably you also have a problem with your abstraction. Rethink your idea.

- A class should contain less than 500 lines of code.


