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

