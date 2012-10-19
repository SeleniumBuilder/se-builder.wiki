Se Interpreter is a command-line tool for playing back Selenium 2 .json files created by Builder. Instead of exporting scripts to <a href="https://github.com/sebuilder/se-builder/wiki/Supported-Languages-and-Frameworks">a specific programming language</a> for playback, you can keep them in their editable .json form and use Interpreter.

Interpreter is currently in beta, and is available from the <a href="https://github.com/sebuilder/se-builder/downloads">downloads page</a>.

## Basic Usage
Interpreter requires Java to run. Selenium Server 2.25.0 is packaged with the download as a convenience, and is located in the `lib` directory.

To play back a script, simply invoke

    java -jar SeInterpreter.jar <path_to_script.json> [<path_to_script_2.json>...]

Interpreter will then start executing the script, starting up a local instance of Firefox to do so.

## Configuring Webdrivers

## Logging
The interpreter uses <a href="http://commons.apache.org/logging/">Apache Commons logging</a> and creates logs for `com.sebuilder.interpreter.SeInterpreter`. Script success/failure is logged at INFO, details about individual steps being run is logged at DEBUG. Failed verifies are logged at ERROR, and failed asserts and crashes are logged at FATAL. If that's too loud, you should be able to <a href="http://commons.apache.org/logging/guide.html#Configuring%20Log4J">configure</a> logging for the SeInterpreter class to be quieter. For example, for completely silent operation, you could invoke

    java -Dorg.apache.commons.logging.Log=org.apache.commons.logging.impl.NoOpLog -jar SeInterpreter.jar <path_to_script.json>

## Using Interpreter as a Java Library

## Extending Interpreter