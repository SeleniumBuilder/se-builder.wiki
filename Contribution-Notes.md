Some notes on getting started with contributing to Selenium Builder.

# Ways to Contribute
* [File Bugs](https://github.com/sebuilder/se-builder/issues)
* [Give Feedback](mailto:david.stark@zarkonnen.com)
* [Create a Translation](https://github.com/sebuilder/se-builder/wiki/Translator-Documentation)
* [Create a Language Exporter](https://github.com/sebuilder/se-builder/wiki/Custom-Exporter-Developer-Documentation)
* [Create a Plugin](https://github.com/sebuilder/se-builder/wiki/Plugin-Developer-Documentation)
* Fork the project, improve things!

# Development Setup
The first thing you'll want to do is to clone the repo to your machine. You can do this by invoking (assuming you have git installed)

    git clone git://github.com/sebuilder/se-builder.git

This will download a local copy of se-builder. If you don't have git installed, you download the source as a zip from [the GitHub page](https://github.com/sebuilder/se-builder).

Next, you will want to tell Firefox to treat this repo as an installed extension. The benefit of this is that you can make changes to Builder, and they will be available upon restarting Firefox. There is no need to recreate an XPI each time.

To do this create a text file called `seleniumbuilder@saucelabs.com`, containing a single line that is the absolute path to the "seleniumbuilder" folder inside the repo. For example, on my setup, this line is `/Users/zar/Projects/SeBuilder/se-builder/se-builder/seleniumbuilder/`.

Then put this file into the "extensions" folder in your [Firefox profile folder](http://kb.mozillazine.org/Profile_folder_-_Firefox). In my case, this is `/Users/zar/Library/Application Support/Firefox/Profiles/k3xrgtby.dev/extensions/seleniumbuilder@saucelabs.com`.

Once you've restarted Firefox you should be prompted about whether you want to install Builder.

It's also a good idea to [create a separate Firefox profile](http://support.mozilla.org/en-US/kb/profile-manager-create-and-remove-firefox-profiles) for development purposes. This keeps your normal Firefox usage unaffected by development work.

# Next Steps
Then, have a look at [the wiki index](https://github.com/sebuilder/se-builder/wiki/_pages) for documentation on how to do specific things like [language exporters](https://github.com/sebuilder/se-builder/wiki/Custom-Exporter-Developer-Documentation) or [new translations](https://github.com/sebuilder/se-builder/wiki/Translator-Documentation).

If you need any help, feel free to [contact](mailto:david.stark@zarkonnen.com).