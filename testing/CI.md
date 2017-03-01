# Continuous integration

## CI pipeline

+ *Provide a CI configuration file* (for now only GUI setup is done)
+ Put the file in the repository
+ Connect to server after each push to the remote repository (done automatically)
+ Fire all the light tests (heavy algorithms tests are part of .dll which is excluded in usual test run)

Algo test will be heavier so:
+ Build server which will fire all of those tests once without being triggered by GitHub
+ Fire once in a week or overnight

## AppVeyor

* [Website](https://www.appveyor.com/)
* Works with Windows and .NET by default (called Travis substitute for Windows)
* Free for Open Source projects
* No setup required and zero maintenance
* [Allows to categorize tests](https://www.appveyor.com/docs/running-tests/)
* [Configured through .yml file](https://www.appveyor.com/docs/appveyor-yml/)
* [Integrates with GitHub](https://www.appveyor.com/docs/team-setup/)
* [Has enough preinstalled software](https://www.appveyor.com/docs/installed-software/#operating-system)
* [Has enough databases and services](https://www.appveyor.com/docs/services-databases/)
* [Allows to deploy through FTP](https://www.appveyor.com/docs/deployment/ftp/)
