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

Or you can construct <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/com/sebuilder/interpreter/Script.html">Script</a> objects programmatically:

    Script script = new Script();
    Script.Step s = new Script.Step(new Get());
    s.stringParams.put("url", "http://www.sebuilder.com");
    script.steps.add(s);
    script.run();

See the <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/">Javadoc</a> (also part of the download package) for more information.

## Extending Interpreter
The interpreter can be extended in two major ways: adding new WebDriver implementation factories, and adding new step types. Both work by implementing interfaces and then making the resulting classes available on the classpath.

To add a new WebDriver implementation, extend <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/com/sebuilder/interpreter/webdriverfactory/WebDriverFactory.html">WebDriverFactory</a>, and put the resulting class into the `com.sebuilder.interpreter.webdriverfactory` package. You can then use this factory from the command-line by setting `driver` to its name. Interpreter will instantiate a `com.sebuilder.interpreter.webdriverfactory.<YourFactoryName>` object and use it to create drivers.

To add a new step type, extend <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/com/sebuilder/interpreter/StepType.html">StepType</a> and put the resulting class into the `com.sebuilder.interpreter.steptype` package. You can then use the name of the class in .json files, so a step of type `Foo` will result in a <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/com/sebuilder/interpreter/Script.Step.html">Script.Step</a> with a `type` of `com.sebuilder.interpreter.steptype.Foo`.

The <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/com/sebuilder/interpreter/StepType.html#run%28com.sebuilder.interpreter.TestRun%29">run()</a> method of your new step type should perform whatever action the step type consists of. The <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/com/sebuilder/interpreter/TestRun.html">TestRun</a> `ctx` object supplied lets you <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/com/sebuilder/interpreter/TestRun.html#driver%28%29">access</a> the driver object and has convenience functions like <a href="http://sebuilder.github.com/se-builder/interpreter/javadoc/com/sebuilder/interpreter/TestRun.html#locator%28java.lang.String%29">Locator locator(String name)</a> to easily get the parameters of the step you're executing.

Note that your StepType objects should be stateless - a step's parameters are stored in the Step objects in the Script, and the playback code works by calling the run function, passing in the state at that time.