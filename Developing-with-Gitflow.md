## Gitflow Branching Strategy

The UFS development process is inspired by the [Gitflow](https://nvie.com/posts/a-successful-git-branching-model/) branching strategy, which provides clear protocols for code management and development work that keep development on track, particularly in a complex forecasting system like the UFS. Within an authoritative repository, Gitflow organizes development using a series of branches with strict functions:

- `develop`: This is the main development trunk. All code development uses this branch for syncing and coordination. Updates to the `develop` branch can only be performed by a code manager after the code has been approved by a team of reviewers. 
- `master`/`main`: This branch represents the mature part of the development. It will be either released to the public or put into operations. It is updated less frequently than the `develop` branch and follows a strict testing protocol before it is updated. Updates to `master` can only be done by the code manager after all tests have been completed and reviewed by assigned reviewers.
- `release`: This branch is created once the development code is ready to be "frozen" for a) release to the community or b) transition to operations. Exhaustive testing is performed on the release branch, and bugs found are corrected and applied to this branch. Release branches are regularly merged back to `develop` to ensure that bug fixes get back to the main development trunk. 
- `feature` branches: These are the branches where developers work. They are created off of the `develop` branch to explore new ideas. 
- `bugfix` branches: These branches exist to address a problem, or "bug", in the `develop` branch code functionality. They are fixes to existing functionality rather than new features and will be merged into `develop` when finished and tested.  
- `hotfix` branches: These are bugfix branches to address immediate fixes to released code. These are temporary branches that are created to address a specific issue and should be deleted after the code is merged back to `develop`/`master`/`release` branches and tested. 

## Contributions to Development

Contributions to UFS repositories are made via a [Fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-forks) and [Pull Request (PR)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) model. GitHub provides a thorough description of this contribution model in their [Contributing to a Project Quickstart](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project), but the steps, with respect to UFS contributions, can be summarized as:

- [Fork](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project#forking-a-repository) the desired repository into your personal GitHub account.

- [Clone](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project) your fork onto your development system.

- [Create a branch](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project#creating-a-branch-to-work-on) in your clone for your changes. Typically, this will be a `feature`, `bugfix`, or `text` (documentation-only) branch. 

- [Make, commit, and push changes](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project#making-and-pushing-changes) in your clone / to your fork. 

- When work is complete, [create a pull request](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project#making-a-pull-request) to merge your changes into the `develop` branch of the authoritative repository.

For future contributions, developers may delete and then recreate their fork or configure the authoritative repository as a [remote repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/configuring-a-remote-repository-for-a-fork) on their clone and [sync upstream changes](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork) to stay up-to-date with the official repository.

Note that these are general guidelines for UFS code management. The code management principles for specific repositories are set by the code managers for those repositories, and developers should refer directly to them.  

Thank you to the UW Development Team for their summary of the Fork and Pull Request model. 

