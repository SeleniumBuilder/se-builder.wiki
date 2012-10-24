Se Builder supports creating scripts in both Selenium 1 and Selenium 2, and [converting](https://github.com/admc/se-builder/wiki/Version-Conversion) between the two.

## Selenium 1
![Selenium 1 steps in Se Builder](http://zarkonnen.com/sebuilder/selenium1.png)

For Selenium 1, all standard step types can be added to scripts, exported, played back in-browser or using Selenium RC. See [the Selenium documentation](http://release.seleniumhq.org/selenium-core/1.0.1/reference.html) for details on these steps (actions).

## Selenium 2
![Selenium 2 steps in Se Builder](http://zarkonnen.com/sebuilder/selenium2.png)

Selenium 2 does not have a concept of step types as such, since it is a more free-form API. For reasons of compatibility and ease of editing, Se Builder defines step types closely patterned on those of Selenium 1. Not all Selenium 1 steps have a corresponding step yet, but work on this is in progress.

Within Se Builder, the [Selenium 2 Step Support Table](https://github.com/admc/se-builder/wiki/Selenium-2-Step-Support-Table) displays an overview of what steps there are, how they map onto Selenium 1, whether they can be exported to Java or Python, and whether they can be played back.

### Saving and exporting
Scripts can be saved to a Builder-specific [JSON format](https://github.com/sebuilder/se-builder/wiki/JSON-Format) or exported as simple Java or Python code. The JSON format can also be played back by a [standalone interpreter](https://github.com/sebuilder/se-builder/wiki/Se-Interpreter), allowing you to keep your scripts in an easily editable format.

### Local playback
Most step types can be played back in-browser due to Se Builder incorporating the WebDriver plugin used by Selenium RC to play back tests.

### Remote webdriver playback
Scripts can be played back on a remote Selenium server.