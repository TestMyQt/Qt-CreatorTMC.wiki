Tests are located in the `test` directory.

The tests are built using the `testmycode.pro` file.

To get the tests working in QtCreator you must define the additional arguments to `qmake` as following:

1. Choose the "Projects" section.
2. Choose the "Build" option.
3. If this is your first time getting the tests working, add a new build configuration named "test" by cloning your selected configuration. Otherwise, skip to step 4.
4. In "Build steps", click on the "Details" arrow.
5. Add the line `CONFIG+=test` into the field "Additional arguments".
6. Build using the `test` option in the build sidebar.
7. Tests should now work.