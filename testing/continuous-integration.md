# Continuous integration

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

## Details

Whole building pipeline is included in `appveyor.yml` file. It specifies type of
the environment used (Windows Server 2012), all necessary services (like IIS)
and some environmental variables. Then it performs all custom stages of build
script:

1. Clone repo
2. Re-install Node.js to required version, install NuGet and npm packages
3. Build the .NET solution, build Angular application
4. Package artifacts
5. Bind REST API to IIS & extract test data
6. Run tests for:
    a. Native code
    b. .NET code (without *Algorithm* category)
    c. Typescript unit tests
    d. End-to-end tests
7. Upload artifacts
