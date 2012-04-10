The Selenium 2 script format is intended to bridge between the strict list of steps in Selenium 1 and the Selenium 2 API. Selenium 2 script files are JSON files composed of a list of steps, such as "get" or "clickElement" which have named parameters. Here is a simple example:

    {
      "seleniumVersion": "2",
      "formatVersion": 1,
      "steps": [
        {
          "type": "get",
          "url": "http://www.sebuilder.com/"
        },
        {
          "type": "verifyTextPresent",
          "text": "Open Source Software"
        }
      ]
    }

The list of available commands and their parameters is still amenable to change. The most up to date list is currently available [from here](https://github.com/admc/se-builder/blob/master/seleniumbuilder/chrome/content/html/js/builder/selenium2/selenium2.js#L27).

- locators
- versioning policy