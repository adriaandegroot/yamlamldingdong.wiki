# Welcome to the yamlamldingdong wiki!

## General notes

`set(CMAKE_AUTOMOC ON)`

has to be added to CMakeLists.txt or CMake won't compile a QML object properly. All the examples on qt.io are based on qmake, which don't translate word-for-word.

----
Pesty nonsense with the location of `main.qml` and where and when it's loaded. It's loading `main.qrc` with a `fromLocalFile` call because `QUrl` is obnoxious. I'll try to figure it out. (17 Oct)

----

Branch on 10/17 was supposed to "branch off" from regular ydd master... *sigh*
