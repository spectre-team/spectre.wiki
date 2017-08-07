**Welcome to the project Spectre wiki!**

# Introduction

This wiki contains some general contribution rules to this repository.
Before you contribute, please contact the leader of the Spectre Team,
[Grzegorz Mrukwa](mailto:Grzegorz.Mrukwa@polsl.pl).

# Technological stack

Right now, we're using:

- C# (.NET) - for serving REST API
- c++ - for the implementation of algorithms
- TypeScript (Angular) - web client

[Here](./Setup) is short setup guide.

Short guidelines have been prepared for each technology, either in
[coding convention](./Coding-conventions), [testing](./Testing) or
[documentation guidelines](./documentation-guidelines).

# General remarks

* Each code file should be started with standard header for Apache licence
* Branches should be published outside, to GitHub, just when the task starts
* Branch with new feature should be prefixed `feature/`, branch which resolves
errors should be prefixed `hotfix/`
* 2 reviewers must accept the code during code review (with exception of Angular
where only one reviewer is needed)

For the ease and convenience of development, some [frameworks](./frameworks)
have been introduced. If you familiarize with them, it may save you a lot of
work.

# Other

For now, very simple [user stories](./User-stories) have been created.
