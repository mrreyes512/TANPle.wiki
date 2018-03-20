Have an idea and want to contribute?

* Clone the TANPLe repo
* Follow the [Installation Walkthrough](https://gitlab.one.twcbiz.com/mreyes/TANPle/wikis/home#installation) on the wiki
* Create a feature branch (see git flow below)
* Validate your branch passes the [unit tests](https://gitlab.one.twcbiz.com/mreyes/TANPle/wikis/contributing#unit-tests)
* Submit a [![Merge Request](www/button_merge_request.png)](https://gitlab.one.twcbiz.com/mreyes/TANPle/merge_requests)


Git Flow
-------------------------------
This project's branching model protects the Master and Develop branch from direct commits and merges in from Feature branches.
We consider Master to be the main branch where source code reflects a production-ready state.
We consider Develop to be the main branch where source code reflects a state with the latest delivered development changes for the next release.

Installing a git flow client will help to ensure that feature branches are forked and merged appropratly. I recommend installing via Homebrew:
```
$ brew install git-flow-avh
```
This will allow the below commands:

![Git Flow Commands](www/git_flow_commands.png)

**Please start your work** with `git flow feature start MY_FEATURE`. This will fork the Develop branch and create your local branch: *feature/MY_FEATURE*

Make your changes and test.

**Once complete with work** push your feature branch with: `git push origin feature/MY_FEATURE` then submit a [![Merge Request](www/button_merge_request.png)](https://gitlab.one.twcbiz.com/mreyes/TANPle/merge_requests) through Gitlab, and profit!


Unit Tests
-------------------------------
> TODO: finish feature/unit_test branch for testing

Versioning
-------------------------------
We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/your/project/tags).


More References
-------------------------------
* [Vincent Driessen's branching model](http://nvie.com/posts/a-successful-git-branching-model/)
* [Git Flow cheat sheet and Homebrew installation](https://danielkummer.github.io/git-flow-cheatsheet/)
