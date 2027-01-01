This is the source code folder of DB-WEAVE, a textile
CAD/CAM system. See http://www.brunoldsoftware.ch for
more information.

Building DB-WEAVE
-----------------

The current version uses C++17, CMake 3.21 or newer and Qt 6.5 or
newer (Core, Gui, Widgets, PrintSupport and Svg). The default build
also uses Qt SerialPort for loom control and Qt Test for unit tests.
The original C++Builder 5 sources are on the legacy branch.

With Ninja and a compiler matching your Qt installation on PATH,
run these commands from the repository root. If CMake cannot find
Qt, set CMAKE_PREFIX_PATH to the directory of your Qt kit.

    cmake -S . -B build -G Ninja
    cmake --build build
    ctest --test-dir build --output-on-failure

To build without loom support or the Qt SerialPort dependency,
add -DDBWEAVE_NO_LOOM=ON to the first command. To skip the tests
and the Qt Test dependency, add -DDBWEAVE_BUILD_TESTS=OFF and
omit the ctest command.

See packaging/README.md for platform-specific packaging instructions.

The whole project is licensed under the GPL v3 or later.
See LICENSE for details.
