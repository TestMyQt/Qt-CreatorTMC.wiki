Here's a basic example of using the `run-tests` command of `$CLI_JAR`. Download a "Hello world" [zip file](https://tmc.mooc.fi/exercises/36451.zip) from the MOOC site, extract it and cd into the new directory `Week0/0_0_helloworld`. Run `make clean` to avoid an error condition and then `java -jar "$CLI_JAR" run-tests --exercisePath . --outputPath results.txt`. You can view the test results with `cat results.txt`.

Experiment by changing a line in the file _test/test_source.c_:
`char* rightString = "Hei maailma!\n";  // No longer "Hello World!"`

Repeat the `run-tests` command. The content of `results.txt` should now indicate a test failure.