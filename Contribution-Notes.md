Some notes on getting started with contributing to Selenium Builder.

# Ways to Contribute
* [File Bugs](https://github.com/sebuilder/se-builder/issues)
* [Give Feedback](mailto:david.stark@zarkonnen.com)
* [Create a Translation](https://github.com/sebuilder/se-builder/wiki/Translator-Documentation)
* [Create a Language Exporter](https://github.com/sebuilder/se-builder/wiki/Custom-Exporter-Developer-Documentation)
* [Create a Plugin](https://github.com/sebuilder/se-builder/wiki/Plugin-Developer-Documentation)
* Fork the project, improve things!

# Development Setup
First, clone or download the .zip file of this repo.

Next, you will want to tell Firefox to treat this repo as an installed extension. The benefit of this is that you can make changes to Builder, and they will be available upon restarting Firefox. There is no need to recreate an XPI each time.

To do this copy the seleniumbuilder@saucelabs.com folder. 

Then put this file into the "extensions" folder in your [Firefox profile folder](http://kb.mozillazine.org/Profile_folder_-_Firefox). You can find this profile folder by going to (for Mac OS) Firefox -> Help -> Troubleshooting Information -> Profile Folder -> Show in Finder. Then go in to find the extensions folder.

Once you've restarted Firefox you should be prompted about whether you want to install Builder.

It's also a good idea to [create a separate Firefox profile](http://support.mozilla.org/en-US/kb/profile-manager-create-and-remove-firefox-profiles) for development purposes. This keeps your normal Firefox usage unaffected by development work.

# Next Steps
Then, have a look at [the wiki index](https://github.com/sebuilder/se-builder/wiki/_pages) for documentation on how to do specific things like [language exporters](https://github.com/sebuilder/se-builder/wiki/Custom-Exporter-Developer-Documentation) or [new translations](https://github.com/sebuilder/se-builder/wiki/Translator-Documentation).

If you need any help, feel free to [contact](mailto:david.stark@zarkonnen.com).