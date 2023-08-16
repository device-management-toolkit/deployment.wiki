``As a team, we may not always be able to deliver the following items for every pull request, however, not delivering on these items should be the exception.  If we decide to not deliver one or more of the items below, it will be a team decision.``

# Goals and Aspirations

**Consistent development patterns through-out the code**
1. Code should read as if written by a single developer using a consistent design pattern
2. Before a different design pattern is implemented, it should be discussed with the team and PO as it could turn into a larger refactoring effort
3. User experience functionality implemented in one area, should be assumed and replicated in other areas of similar UI functionality

    ``example: prompting for passwords when password input is required but omitted when using the command prompt``

**Code coverage**
1. Unit testing coverage should always stay level or go up.
2. End-to-end testing failures need to be reviewed and understood quickly to avoid systemic bugs.

**Pull Request Scope**
1. Pull requests should cover a single scoped change in the code.  Examples:

    - Adding a feature
    - Fixing a bug
    - Refactoring a function or library
2. Pull requests should only have a single commit message.  The common exception is merges from main into the PR branch.
3. All pull requests should have commits squashed and the PR should be rebased when merging.  

**Pull Request Reviews**
1. Does the commit message adhere to semantic commit message conventions?

    - feat: A new feature
    - fix: A bug fix
    - docs: Changes to documentation
    - style: Formatting, missing semi colons, etc.; no code change
    - refactor: Refactoring production code
    - test: Adding tests, refactoring tests; no production code change
    - chore: Updating build tasks, package manager configs, etc; no production code change
2. Does it have more than one commit message? If so, only main merges are accepted.
3. All Checks are passing ? 
4. Commit message should briefly describe the exact functionality; also links to the issue it resolves:

    ``Closes#azureboardID``

    ``Closes #githubID``
5. Understand the functionality and code changes. Check for any improvements.
6. Test the functionality and make sure it is not breaking any existing functionality.