# Frontend

Tests prepared for frontend cover whole end user functionality.
They are based on user-stories (or introduce new user-story).

For TypeScript itself no tests are necessary now. They are allowed optionally
if some components need additional testing.

# Toolset

To make user-story testing automatic,
[Selenium framework](http://www.seleniumhq.org/) is used. Such approach allows
to simulate user visit.

Each user-story should be covered by an appropriate functional test. For tests
which are not based on user-stories, a story must be introduced.

**An investigation must be made, which browser will be suitable from the side of
AppVeyor.**

*Please note, that Selenium is working under NUnit framework and enforces its
usage.*
