# TL;DR

[Source](http://blog.stevensanderson.com/2016/10/04/angular2-template-for-visual-studio/)

# Prerequisities

In order to be able to run Angular2 web client prerequisities from article above
must be fulfilled.

We are using **Node.js** in version **v5.3.0**.
*(Maybe we should try another?)*

# IIS configuration

In order to run tests in Selenium, web client must be running for all the time.

Therefore you should install IIS. To do this, perform steps described in
[IIS cofniguration / Windows desktop operating systems](https://docs.microsoft.com/en-us/aspnet/core/publishing/iis).

Then, you open Internet Information Services Manager, navigate to:
your_pc -> Sites -> Web Sites (right-click) -> Add web site

Name: *Spectre*
Physical path is the path to deploy directory in repo directory.
Type: https
SSL certificate: IIS Express development certificate

**Important:** you must enter Properties -> Security of Spectre.Angular2Client
directory and add IIS_IUSRS with Full Control permission.

# How to open our website?

You right-click out Spectre.Angular2Client in solution and press "Publish".
We are publishing to local IIS server - config script is prepared.
