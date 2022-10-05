# Setting up the Development Environment for Developing FSC4J

- Download and install JDK 11
  - Windows, macOS: AdoptOpenJDK
  - Linux: `sudo apt-get install openjdk-11-jdk`
- Download and install Eclipse IDE for Eclipse Committers 2021-12 R
  - The Error Log will contain some entries (see [[Eclipse 2021-12R Error Log]])
- Clone `https://github.com/fsc4j/eclipse.jdt.core` and check out branch `fsc4j`
- Import the `eclipse.jdt.core` project into the workspace
- Eclipse will report the problem "An API baseline has not been set for the current workspace". Right-click the problem and select Quick Fix -> Select or create an API baseline -> Finish -> Add Baseline... -> An existing Eclipse installation directory. The running Eclipse installation's location will be pre-filled; just enter name `Eclipse 2021-12` -> Finish -> Apply and Close -> Build.
- To launch an Eclipse instance including the `eclipse.jdt.core` plugin from the workspace: Run -> Run Configurations... -> Eclipse Application -> New Configuration... -> Run a product: `org.eclipse.epp.package.committers.product` -> Run. You will get a single Validation problem warning, about `org.apache.httpcomponents.httpclient`. It can safely be ignored.
  - Note: in case of problems, be sure to select Workspace Data -> Clear -> Workspace in the Run Configuration.
- To test that the changes in the workspace are indeed in effect when running, navigate to method `org.eclipse.jdt.internal.compiler.parser.Scanner.internalScanIdentifierOrKeyword`, find the place where keyword `break` is detected and change it so that `breek` is detected instead. Then run and notice that keyword `breek` is properly recognized by the compiler. (Note: it is not recognized by the syntax highlighter.)

## Execution environment descriptions
- You also want to install execution environment descriptions. (If you do not, you will get a warning "Execution environment references were not checked for 'org.eclipse.jdt.core' because no environment descriptions are installed.".) Help -> Install New Software... -> Work with: The Eclipse Project Updates -> API Tools Execution Environment Descriptions -> Finish.

## Building the parser

Eclipse JDT uses a table-based LALR parser to parse Java code. The tables are generated from `grammar/java.g` using [JikesPG](https://github.com/jikespg/jikespg). To rebuild the tables, run `scripts/build-parser.launch`. Clone the `fixes-combined` branch of the JikesPG repo and compile. Then, set the `JIKESPG` variable to the file path of your JikesPG executable (e.g. `/path/to/repo/src/jikespg`) via Eclipse Preferences -> Run/Debug -> String Substitutions.

## Running the FSC4J test suite

To run the FSC4J test suite, run `s4jie2-tests/runner/org/eclipse/jdt/core/s4jie2TestSuite.java`. You should get `All tests passed.` in the console.

The FSC4J test suite requires that you set the following environment variables in your run configuration:
- `JUNIT_PATH` should be the path to a JUnit Platform Console Standalone `.jar` file. E.g.: `/path/to/junit-platform-console-standalone-1.7.0.jar`
- `FSC4J_RUNTIME_PATH` should point to either a directory or a JAR file containing the FSC4J runtime .class files. Typically, you will be pointing to the `bin` directory of the `io.github.fsc4j.runtime` project.