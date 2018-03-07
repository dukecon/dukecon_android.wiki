# Logging
Since _Dukecon_ app heavily uses advantages of _Clean Architecture_ by using _plain kotlin modules_ (aka no dependecy on Android framework), we need a solution working with both types of modules (Android, plain kotlin, plain java)

These seems to be usual ways to do logging in Android with kotlin:
* "old" Android libs with no dependecy on Android (Timber ?)
* AnkoLogger
* kotlin-logging

## Timber
is a _Android library project_, not tested yet with plain kotlin modules.

## AnkoLogger
Is a part of [Anko Kotlin Project](https://github.com/Kotlin/anko) Uses own kotlin notation. Probably #1 if using Anko. What is not our case

## kotlin-logging
[Kotlin-Logging](io.github.microutils:kotlin-logging) has a dependency on SLF4J which is usually used with java project and has multiple Android frontends.

* default impelemntation _org.slf4j:slf4j-android_ uses Android Logger
* [logback-android](https://github.com/tony19/logback-android) very powerful but also quite a heavy in terms of size and dexcount 




