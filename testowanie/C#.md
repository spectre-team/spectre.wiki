# C#

https://github.com/nunit/docs/wiki

# NUnit do testowania C#?

## Mo¿liwoœci:
1. Testowanie C#, F#, a nawet c++
2. Fajne

## xUnit frameworks:

-NUnit ? The most known, extensible and portable(yes, you can run your tests on Mono for Linux and Mac) unit-testing framework in the .Net world. It comes with descent test adapters for Visual Studio 2013 - ... as well as standalone GUI and command line runners__

-MSTest (Visual Studio Test) ? the most conservative and slow evolving unit testing framework with only one good thing: it is built-in to the Visual Studio. So, you can always rely it is there.__

-xUnit ? the "bleeding edge" unit testing framework, beloved by many developers, even from Microsoft. This is community based open source project, written by the original inventor of NUnit 2.0__

-Gallio Icarus and MbUnit ? the most feature reach Test Runner, Test Reporter and Unit testing framework. It is still popular in many .NET shops, especially for running Selenium WebDriver UI tests... Unfortunately, it is not being maintained since 2012. :skull:


# Tool+Description
## CSUnit 	
XUnit based framework which supports all .NET languages and integrated with Resharper 
### Pros:	
. Open Source__
. Easy to use GUI__
. Statistics per test__
. Search capabilities across test, output & statistics__
. Parameterized & data-based testing__
. Rich set of attributes & assertions__	
### Cons:
. Doesn’t support .NET 4.0 but does for .Net 3.5 & earlier versions__
. No autogeneration of test code__
. No automatic linking of bugs and need configuration__


## NUnit 	
xUnit based framework and supports all .NET languages. One of the popular & reliable tool. This is integrated with Resharper 	
### Pros:
. Open Source__
. Independent test runner__
. Fast__
. Integration with 3rd Party tools for continuous Integration( Jenkins etc)__
. Selective running of test cases__
. Reliable tool__
. Reports generation__
. Asynchronous execution__
### Cons:
. Not tightly integrated with Visual Studio__
. No auto generation of test code__
. No automatic linking of bugs and need configuration__


## MSTest 	
Command line visual studio unit framework for executing visual studio generated unit tests 	
### Pros:
. Integrates with Visual Studio__
. Code Coverage is integrated__
. Build Server is integrated__
. Auto generation of unit tests__
. Automatically links bugs in Team Foundation Server__	
### Cons:
. Slower__
. Tricky to integrate with 3rd party tools for Continuous integration__
. Rich Reporting not available__
. No asynchronous test execution__


## XUnit.Net 	
Free and community based .NET unit testing tool 	
### Pros:
. Freshly written framework for the evolved .NET platform__
. Flexible & cleaner code__
. Create Test as Objects instead of methods__
. Integrated tightly with MSBuild and stop the build in case of any failures in test run__
. Features lot similar to NUnit__
### Cons:
. Lack of documentation__
. Can’t run ignore test manually like Nunit__
. Don’t provide text message for failed assertion__
. No auto generation of test code__