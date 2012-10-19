Se Interpreter is a command-line tool for playing back Selenium 2 .json files created by Builder. Instead of exporting scripts to <a href="https://github.com/sebuilder/se-builder/wiki/Supported-Languages-and-Frameworks">a specific programming language</a> for playback, you can keep them in their editable .json form and use Interpreter.

Interpreter is currently in beta, and is available from the <a href="https://github.com/sebuilder/se-builder/downloads">downloads page</a>.

## Basic Usage
Interpreter requires Java to run. Selenium Server 2.25.0 is packaged with the download as a convenience, and is located in the `lib` directory.

To play back a script, simply invoke

    java -jar SeInterpreter.jar <path_to_script.json> [<path_to_script_2.json>...]

Interpreter will then start executing the script, starting up a local instance of Firefox to do so.

## Configuring Webdrivers
You can choose which Webdriver implementation to use by adding a `--driver=<drivername>` argument. Currently, only the following drivers are supported out-of-the-box. (But see below for how to extend Interpreter.)

* Firefox
* Remote

Note that these names must match exactly, including capitalization.

You can then further configure the driver by adding `--driver.<config_key>=<config_value>` arguments. In general, the key/values are passed into the driver as capabilities, with the following exceptions:

Firefox:
* binary: location of the Firefox executable to use
* profile: location of the profile folder to use

Remote:
* url: remote URL to connect to

### Example: Using RemoteWebDriver

    java -jar SeInterpreter.jar --driver=Remote --driver.browserName=firefox --driver.url=http://myservr.com/wd/hub/ script.json

## Logging
The interpreter uses <a href="http://commons.apache.org/logging/">Apache Commons logging</a> and creates logs for `com.sebuilder.interpreter.SeInterpreter`. Script success/failure is logged at INFO, details about individual steps being run is logged at DEBUG. Failed verifies are logged at ERROR, and failed asserts and crashes are logged at FATAL. If that's too loud, you should be able to <a href="http://commons.apache.org/logging/guide.html#Configuring%20Log4J">configure</a> logging for the SeInterpreter class to be quieter. For example, for completely silent operation, you could invoke

    java -Dorg.apache.commons.logging.Log=org.apache.commons.logging.impl.NoOpLog -jar SeInterpreter.jar <path_to_script.json>

## Using Interpreter as a Java Library
You can use Interpreter.jar as part of a larger program too. To play back a script, you can <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/com/sebuilder/interpreter/IO.html#read%28java.io.Reader%29">read in</a> a Script or <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/com/sebuilder/interpreter/IO.html#parse%28org.json.JSONObject%29">parse</a> a JSONObject, then call <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/com/sebuilder/interpreter/Script.html#run%28%29">run()</a> on it.

See the <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/">Javadoc</a> (also part of the download package) for more information.

## Extending Interpreter