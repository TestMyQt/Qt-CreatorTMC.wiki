The first thing is to clone or download the [tmc-langs sources](https://github.com/testmycode/tmc-langs) and compile the module with `mvn clean package` and `mvn clean install -U`.

For this to work the environment variable `JAVA_HOME` should be set to something like `"$HOME/jdk1.8.0_144/jre"` or wherever you have the Java Runtime Environment installed.

When you are done with the compilation phase you have a new file of interest, `tmc-langs-cli-*.jar`. It's convenient to use an environment variable to store the full path of the file name as in `export CLI_JAR="$HOME/tmc/tmc-langs-master/tmc-langs-cli/target/tmc-langs-cli-0.7.7-SNAPSHOT.jar"`. Test that you have everything working with `java -jar "$CLI_JAR" help`. You should see a help message printed on the terminal.

Tests can be ran locally using the `run-tests` command of `$CLI_JAR`. Here's how to run the tests for a C programming course's "hello world" exercise:
1. Download and extract [https://tmc.mooc.fi/exercises/36451.zip](https://tmc.mooc.fi/exercises/36451.zip)
2. `cd Week0/0_0_helloworld`
3. Run `make clean` to avoid a possible error condition
4. `make`
5. `java -jar "$CLI_JAR" run-tests --exercisePath . --outputPath results.txt`
6. Have a look at the results with `cat results.txt`

Experiment by changing a line in the file _test/test_source.c_:
`char* rightString = "Hei maailma!\n";  // No longer "Hello World!"`

Rerun the command of step 5. The test should now fail.

The point of this short text is to give an idea of how to get started in investigating the workings of tmc-langs in general and tmc-langs-make in particular. The next step is to figure out how to use and/or extend the TMC system so that it can be used to test small student projects written in Qt C++ using the Qt Creator IDE. It seems Qt Creator doesn't directly support "traditional" makefiles so the solution is more complex than just directly using tmc-langs-make.