# TL;DR

[Source](http://blog.stevensanderson.com/2016/10/04/angular2-template-for-visual-studio/)

# Prerequisities

In order to be able to run Angular2 web client prerequisities from article above
must be fulfilled.

We are using **Node.js** in version **v5.3.0**.

# IIS configuration

In order to run tests in Selenium, web client must be running for all the time.

Therefore you should install IIS. To do this, perform steps described in
[IIS cofniguration / Windows desktop operating systems](https://docs.microsoft.com/en-us/aspnet/core/publishing/iis).

Then, you open Internet Information Services Manager, navigate to:
your_pc -> Sites -> Default Web Site (right-click) -> Add application

Alias: *spectre*
Path is the path to Spectre.Angular2Client directory in solution.

**Important:** you must enter Properties -> Security of Spectre.Angular2Client
directory and add IIS_IUSRS with Full Control permission.
