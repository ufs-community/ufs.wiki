Many of the components that are used in UFS applications are community-developed software packages that are also used in other modeling systems. The development teams for these components have created their own repositories and policies (for example, the Modular Ocean Model - [MOM6](https://github.com/NOAA-GFDL/MOM6-examples/wiki)). The policies that are outlined here are not intended to replace those of well-established efforts. They apply mainly to the UFS application repositories, which are "umbrella repositories." The umbrella repositories, such as ufs-weather-app, contain files with lists of links to their constituent components rather than source code. The policies also apply to the contents of repositories such as ufs-weather-model, which contain source code that is managed by UFS collaborators.

## GitFlow for UFS

Code Management of Repositories under EMC management using GitFlow 

Repository code management can get very messy very fast if there are not uniform standards applied across all repositories. Many times, the applications of standards are left to individual code managers, which leads to a plethora of visions and philosophies. With the transition to an open development platform and our movement to coupled modeling, where there are multitudes of authoritative repositories, it is critical that we apply the same standard across all the repositories. This approach serves two purposes - setting strict standards provides code managers with clear instructions on how code management should be done; and it also provides developers with procedures on how to create branches in the different authoritative repositories that they work in. 

1.0 What is Gitflow ?

The idea of Gitflow originated from a blog that was written by Vincent Driessen in 2010. The original blog can be seen here. Gitflow is a philosophy for managing branches in a development repository. It is very clean and straightforward and has been adopted as the standard for code management all over the world. The figure from Vincent’s blog is reproduced below.  

This is not a new idea and many code development communities are well aware of this approach.  While the main idea has been for getting codes released for the public, the same principles apply for getting codes ready for transition to operations.  At its heart the concept of Gitflow is a series of branches with strict functions

develop: This is the main development trunk. All code development uses this branch for syncing and coordinating. This is different from the master in very definite ways. Updates to develop can only be done by the code manager after the code has been approved by a team of assigned reviewers 

master: This is the branch that is the mature part of the development. It is the one that will be either released to the public or will be put in operations etc. It is updated much less frequently than the develop branch. It follows a strict testing protocol process before it is updated. Updates to master can only be done by the code manager after all the tests have been completed and reviewed by assigned reviewers

feature: These are the branches where developers work. They are always created off of the develop branch to develop new ideas. 

release: This branch is created once the development reaches a certain stage that you are ready to “freeze” the code for a) release to the community and b) transition to operations. A release branch is where detailed exhaustive testing happens and bugs are fixed. This branch keeps getting merged back to develop to ensure that bug fixes get back to the main development trunk. 

hotfix: This is a bugfix branch that is only created from the master. This is to address immediate fixes that were overlooked in the testing process (it will happen, rest assured). 

 
Figure 1: A Git Flow branching Strategy taken from Vincent Driessen’s blog


2.0 So how does it work ? 

In the figure illustrated above we started from a release version 0.1 in the master, from which a develop branch was created. You can alternatively start from a develop branch and then create  a master at the end of the development process. Either way is fine as long as there is a starting point. 

Once development starts, you create your feature branches off of develop and that follows the standard development process. Once feature branches are incorporated into develop, they should be deleted. This is very very critical. Feature branches should be just that, addressing a specific development (or fix). If they are not deleted they tend to become permanent branches and it becomes difficult to isolate issues. For example, if developer A is working on multiple capabilities using a single feature branch, and then tries to put them all back into the develop branch, and it breaks code functionality then it becomes very difficult to address which one of the developments was responsible. Having temporary feature branches also ensures that new development starts from the top of the develop branch by forcing developers to create new branches. Monitoring dormant feature branches becomes a large and burdensome task for the code managers so it is imperative that some level of self policing be undertaken. During development process developers should regularly sync their feature branch with the develop branch to ensure that they stay abreast with other developments and avoid nasty surprises during the merge back with the develop branch.

At some point in the development process, the development team feels comfortable enough to have a release to the public (or to transition a model to operations). At this point, a release branch is created. The purpose of the release branch is to isolate it from regular development. In that sense, the release branch should be created only once from the develop branch and not regularly updated from develop, except under strict circumstances. The release branch is where extensive testing occurs. In the operational environment, this is where the retrospectives are run. The release branch is used primarily to prepare the model for final release so ideally it has bug fixes and enhanced documentation, all of which should regularly go back to develop. It will happen that there may be a feature needed in the release branch that was discovered during the testing phase. In those instances, it is ok to create a feature branch off of the release branch, ensure that it works, and put this back into the develop branch as well. In rare instances you may want to update the release branch with the develop branch during the testing process. This should be done very carefully as answer changing results may require restarting of the testing process. Due to the risks involved, we do not recommend regular updating of the release branch with the develop branch [Note, the other way around, that is the regular updating of the develop branch with the release branch should continue to happen].

Once all testing is complete, the release branch should then be sent to the master and a new tag created. Note that the master is not created directly from develop but follows the release branch approach to ensure thorough testing. After the merge with master and the creation of a new tag, the release branch should be deleted for the same reasons enumerated in the feature branch discussion.   

Once the code is released or is in operations or both, there will be instances when an immediate bugfix is needed (this is guaranteed to occur). The hotfix branch is for that purpose. The hotfix branch originates only from the master. In fact, this is the only branch that is ever created from the master. Its purpose is to address a critical necessary issue and it should be treated like an emergency fix. Once the fix is ready then that is propagated to both the master and the develop branch [Note, if the hotfix was done in the middle of a release branch testing then you may have to put this fix in the release branch as well]. Once again the hotfix branch is deleted as soon as it has finished merging into the other branches.

The master and develop are the two main branches for an authoritative repository, and updates to these repositories can only be done by the code manager. The develop is what we have traditionally referred to as the trunk in svn and serves the same purpose. It is the branch from where all development happens and is tracked. The master is the very stable version of develop, it will not have all the latest developments, but the features in master would have been thoroughly tested. From a Unified Forecast System (UFS) perspective, where a particular application is built by connecting to corresponding authoritative repositories, then Public Release (or Operational) versions of these applications will always be connected to some tag on master of respective authoritative repositories. [Note: Since development of different applications of UFS will occur at different cycles it is very feasible that different applications will be connected to different tags]. Separating out the “master trunk” into two branches, develop and master also makes for much easier management as operational/release tags will always come from the master, and new developments will always begin from develop.   

2.1 EMC / NCO Interactions (An operations branch)

When it comes to workflows that are transitioned to operations there are two issues - (a) No matter how close development hews to operational paradigm the operational configuration and the development configuration does not always match ; and (b) for support and verification development teams run a workflow that is larger than what is maintained in operations. 

The easiest solution for this is to have an operations branch that prior to being sent to NCO removes all the extraneous pieces that are needed to support development. The operations branch will not be merged with the develop and master branches as they contain the full end to end workflow. The purpose of the operations branch is to maintain an archive of the workflow running in operations. 

2.2 Support branches

An exception to the gitflow situation is if the master is at a later tag (e.g. v5 release) and a fix is needed to an earlier tag (e.g. v4 release). In an operational system such a scenario happens more often than not. In such a situation, a new branch has to be created and tagged. It cannot be deleted and cannot be merged back to the master as that has already moved on.    

Figure 2 : Gitflow with support branch

Figure 2 shows a scenario like that. In this case the development process has moved to the master having a new tag (v 5 here). However, an update to a previous master cannot occur with a simple temporary hotfix branch. In this case, another permanent support branch from the previous tag of the master branch has to be opened (denoted by the purple dot here) to which a hot fix can be applied and a new tag created. The support branch then becomes a maintained branch that can then have bug fixes. But all new developments should go to the develop and then released from the master branch. 

Note that not all tags in the master branch will lead to support branches. These are only needed if previous versions are being used and need updates (in terms of fixes not new developments). In an operational center where multiple versions are being supported across different modeling suites there may be more than a few of these. This should not be a problem as long as they are not used for active development and properly identified.      

2.3 Naming convention

Following a strict naming convention across all authoritative repositories is recommended for several reasons
It provides a habit and discipline to follow the Gitflow process enumerated above 
It allows developers to clearly identify which branch is which without having to regularly engage with the code manager
In repositories with multiple code managers confusion is avoided and there are then no single points of failure

With that in mind the following naming convention is proposed [Note: this naming convention follows standards and are used in common git flow tools]

develop for the develop branch
master  for the master branch
feature/[name] for feature branches
release/[name] for release branches
hotfix/[name] for hotfix branches
support/[name] for support branches

We recommend that the code managers follow this broad guideline. The specific names for the individual developer branches should make it easy for the code managers to identify the issues the branch is trying to address. 

2.4 Forking vs Branching

This recommendation applies only for repositories that will reside on GITHUB, which provides us the option of using forks as well as branches. For those repositories it is recommended that the authoritative repository only include the main branches (develop, master, implementation, support). This repository should only be read/write by the code managers. All other developers should fork from this repository and create feature branches in their own forks. This allows for a clean way to keep track of developments in the authoritative repository and will limit the crowding on that repository. As code development spans a large community this will also make code management a lot easier. While managing “pull” requests (git terminology for requesting merge with the main development trunk) code managers should still create temporary feature branches and ensure rigorous testing protocols are followed before merging into the  develop branch. 

3.0 How will this work with UFS ? 

The Unified Forecast System (UFS) as envisioned will consist of a series of applications. Each of these applications will be an umbrella repository that will point to multiple authoritative repositories. Figure 3 provides a schematic representation of a UFS application. 
 
Figure 3: Schematic representation of a UFS application

What the UFS umbrella repository will contain is a series of configuration files that identifies the different authoritative repository instantations that make up a corresponding application. A tool from NCAR called manage_externals is used to connect to the different repositories. This approach is preferred to using the standard GIT approach of using submodules since the information on the repositories that are connected to the umbrella repository is clearly stated in configuration files that are revision controlled, making management much easier. [Note: The manage_externals tool is used at the umbrella repository level to connect the application to different component repositories. Individual component repositories may vw further connected to other repositories for which they may use submodules or manage_externals. We leave that up to the code managers for the component repositories]. 

Since the number of authoritative repositories that make up a particular UFS application can be significant (all in an open source development) having a well defined branching methodology like Git Flow ensures that overall development follows a clear path. 

Figure 4: A Git Flow representation for a UFS Application
 
While the UFS application is an umbrella repository, nothing precludes us from using the Git Flow methodology for development of this application. Figure 4 provides a representation as to how this will occur. Consider a generic UFS application that uses three components (identified by repos A to C). At the start we have a master version of this application identified by Tag 0.1. This application connects to Repo A (master tag 3.0), Repo B (master tag 2.0) and Repo C (master tag 1.0). Now we consider a development of the coupled system that will require modifications in Repo A and Repo B. We will now create a feature branch in the UFS app repo and point that branch to feature branches in Repo A and Repo B, that will also be created. Note in this instance we leave the connection to Repo C alone as we are not envisioning changes there. After the development is tested in the feature branches in repos A and B, those corresponding feature branches are merged back to Repo A and B develop branches and further tested to ensure that any other development did not break the app. Once ready to release the coupled app, we can create release branches for the app and repos A and B, conduct detailed tests and proceed to create a new master tag for the UFS app that uses the new master tags for repos A and B. 

In this example we limited the development to two repositories. Using clearly identified branching techniques allow the developers to limit themselves to repositories that they want to address. During the development life cycle of this UFS app, Repo C may have its own developments. But since the branches are clearly marked and tagged, these developments will not trip up the UFS app as it would be isolated because of pointing to tag 1.0. Depending upon the application and its stage of development, developers may want to point to slower changing master branch of some repos and faster changing develop branches of other repos. Regardless, when it comes to releasing a UFS app to the public or transitioning to operations, the app should only be pointing to released tags of the different authoritative repositories, thus isolating themselves from developments that can break applications. These different options are only possible with a standardised and clear branching process like in Git Flow.

As a matter of principle, since feature, release and hotfix branches by their very nature are temporary, umbrella repositories should point to either the develop or master branches of the respective authoritative repositories for long term development. Pointing to temporary branches for testing is ok as long as they remain temporary. 

3.1 Naming convention for tags  

Since stable developments of umbrella repositories require connections to tagged branches a systematic naming convention for the tags needs to be followed. Since EMC will be working with externally managed repositories, when connecting to those repositories the naming convention identified here will be superceded by the naming convention of aforementioned repositories

4.0 Handling hierarchical dependencies
 
The umbrella repository approach can lead to potential issues when there are hierarchical dependencies across different component repositories. We may have to face the potential issues raised by repos on different rankings and their dependency on each other, which is beyond the gitflow approach. For examples, in Figure 4, the UFS app is the top level, which is able to use all tags options underneath (tags in Repo A, B, C). However, the Repo A, B & C may have dependence on each other. This may cause additional problems in both management and technique levels. If the Repo C is dependent on Repo A and B, tag combinations from repo A & B may have multiple choices. If two different tags from any of the same repo are used, potential version conflict problems may occur in the further computation of upper ranking UFS repo. Incidentally, this is not an issue related just to umbrella applications but can also occur in any repository layout.   

Since hierarchical repositories are quite common in most complex systems the following rules are proposed to ensure that dependencies work well 

Repo points to lower hierarchy repos through submodules or manage_externals (preferred solution)
A repo higher in the hierarchy may also be called a parent repo.
A repo lower in the hierarchy may also be called a child repo.

Develop and master are the only permanent branches except for potentially support branches required for old tags

The official reference repository should only have develop, master, and support branches. Other types of branches like feature, release, and hotfix branches should be in forks of the reference repository. This keeps the reference repository less cluttered and easier to clone. [Note: This will only work on GITHUB. For VLAB we will have to rely on branches on the authoritative repository]

A parent repo can only point to a tag in a child repo. Tags can be made on the master, develop and support branches. While tags off of master or support branches are for more stable versions, tags can be created off of develop branches as well for more near term developments, akin to beta snapshots  [Note: Temporarily you can point to a branch while in the middle of a development, but longer term repositories must link to tags. This ensures dependencies are accounted for, because a tag indicates that the dependencies have been tested.] 

APIs accessing the repo from another repo must be hardened (that is, infrequently changed) and backward compatible as long as possible. Furthermore, APIs should not depend on particular structures from a parent repo.

Builds should be self-contained yet their options should be readily overridden by umbrella builds from above. That is, a repo should be able to be built without referencing structures from a parent repo, but the build should be responsive to a parent repo’s directives.

Unit and butterfly tests should be possible without references to a parent repo.

The develop tests used to commit to the develop branch may be different and cheaper than the implementation tests used to commit to the release branch, prior to moving to master branch

Some examples of regression testing at the two different levels are provided. Keep in mind that these are just suggestions. The exact nature of regression testing will be determined by the code manager of a particular repository in consultation with their development community. 
For merging to develop
Ensure builds and runs on different platforms
Self-contained unit tests.	
Butterfly test.
Bit for bit identity tests for non answer changing commits
For merging to master (release branch testing)
May test several repos in the hierarchy at the same time.
Full system tests with science evaluation.
Performance test.

Sequence when two repos are changed together, say A points to B.
Modify lower repo B to add API extension without breaking backward compatibility.
Test B with develop tests. Merge repo B back to develop branch and create a tag
Modify upper repo A using API extension. Point to B tag to test. Commit A to develop and create a tag. 
For preparation of a master branch commit, run full hierarchical tests.

5.0 GIT - LFS Support

Having binary files in a repository is not practical as these files cannot be versioned control. However, large binary files are an essential part of earth system modeling, either as fixed configuration files or as necessary forcing files for regression testing. A GIT - LFS (Large File Storage) system that allows the users to store the location of these larger files on the git repositories while the files themselves are stored on a different LFS server would be an essential solution. GITHUB provides the tools for GIT - LFS support (https://git-lfs.github.com/) that can be paired with an LFS server to provide this kind of support. Having this capability will be critical for EMC development. 
 
6.0 Sounds like too much work, is all this really necessary ?

Past experience in working with different repositories has shown that while in spirit many repositories follow this process, some are more disciplined than other. And even in those cases where repositories are disciplined, with time, indiscipline sinks in. This is understandable as there are multiple constraints and deadlines that are enforced upon scientists. Ensuring strict standards across the repositories will help counter this process. Even if slack shows up due to deadline constraints the standards ensure that these are temporary. The naming convention may seem like an unnecessary regulation, but in an environment where development will span multiple agencies and the broader research community, having such an approach will clarify development and avoid pitfalls. 

Moving on from a single well defined authoritative repository to a coupled UFS application where a coupled model is connected to multiple earth component repositories, the needs for well defined rules become absolutely critical, otherwise cross institution development teams that are working on the same application repository will constantly keep tripping over each other. 

There are multiple tools that have been developed (e.g. hubflow and gitflow) that make implementing the Git Flow branching system straightforward for code managers and developers. These tools are not necessary, the main thing is for code managers to adopt the guidelines and they can either use these tools or alternatively provide vanila git instructions to achieve the same goal - a standardized approach to code management across our repository enterprise. Our hope is that this approach will be adopted across the UFS enterprise.
   
References and Links

Driessen, Vincent (2010): A successful Git branching model 
MOM6 repository policies
manage_externals (cesm externals management utility)
hubflow (gitflow for github)
gitflow


## Versioning

This document describes conventions for versioning code in UFS application repositories.

The goals of the versioning system are that it is:
* Simple to implement and understand
* Well documented
* Consistently applied

The proposed UFS versioning system is: vXX.YY.ZZ

Where:
XX -- Release upgrade
Is updated every time there is a release of the UFS application
Requires extensive benchmark testing that documents the skill of the application
Following the gitflow approach, a release candidate branch should be created from the develop branch where the application is extensively tested before moving to the master branch with the release tag
Release applications should ensure, as much as possible, that they are connected to component releases
Release applications should ensure as complete documentation as possible

YY -- Feature upgrade
These are incremented for upgrades in between releases
Should be updated every time
One of the components are updated
A new component is added 
Need not be updated for bug fixes (see bug fix upgrade)
Regression tests need to be completed before incrementing versions

ZZ -- Bugfix upgrade
These are incremented when a bug fix needs to be applied to a release
Since feature upgrades are periods of rapid developments where multiple bugs are expected to be found, it is not necessary to increment this during the feature development phase (in between releases)
All bug fixes that are applied to the master branch (release application) should be applied to the develop branch (develop application) if they have not yet been incorporated in the application yet. However, not all bug fixes that are applied to the develop application need be applied to the release application.  
All version changes should be documented in the wiki associated with the application in GitHub. Version numbers should be accounted for in two ways -- A flat file in the repository, and a tag. The flat file allows for clear identification of the version number away from the repository. Tags allow for users to easily check out a particular version. To avoid an explosion of tags, applications can use the following guidelines for tags
All releases should be associated with version tags
Only major milestones in development need version tags. In between can just be updates that are documented by updating the version number and documenting in the wiki
