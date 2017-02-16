# Continuous integration

## CI mechanisms

+ Provide a CI configuration file
+ Put the file in the repository
+ Connect to server after each push to the remote repository
+ Fire all the light tests.

Algo test will be heavier so:
+ Build server which will fire all of those tests once without being triggered by GitHub
+ Fire once in a week or overnight

## Tools:


# Travis:

+ hosted service
+ free for open source
+ commands to run to test the code are taken from a file named .travis.yml
+ different test code per branch since each branch can have its own version of the .travis.yml file
+ integrated with Github.com
+ No Windows support - only .NET Core and Mono (no MATLAB runtime)


To setup Travis-CI on a github project, all you have to do is:

    add a .travis.yml file at the root of your project
    create an account at travis-ci.com and activate your project

The features you get are:

    Travis will run your tests for every push made on your repo
    Travis will run your tests on every pull request contributors will make


# Jenkins:

+ Have to host, install and configure Jenkins
+ Very common and popular
+ It takes time to configure

[Configure Jenkins](https://blog.couchbase.com/continuous-deployment-with-jenkins-and-.net/)


# Teamcity?

[Comparison of continuous integration software](https://en.wikipedia.org/wiki/Comparison_of_continuous_integration_software)


# AppVeyor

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
