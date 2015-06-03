The base set of code defines some basic routines that are used throughout the library. Some of the features are:
- Byte-swapping
- Debug, warning, and error print statements.
- A compile-time assert macro.
- A wrapper around the standard C `assert()` function that throws a C++ exception. This is useful when doing unit testing to trigger assertions and catch them in the unit test harness.
