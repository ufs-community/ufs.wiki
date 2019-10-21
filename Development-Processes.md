The development process for UFS is inspired by a methodology called Gitflow. Gitflow provides code managers with clear protocols for code management, and developers with protocols for how to create branches in different authoritative repositories. Establishing standard procedures for code managers and developers helps to keep development in a complex forecasting system like UFS on track. The idea of Gitflow originated from a blog that was written by Vincent Driessen in 2010. The original blog [can be seen here](https://nvie.com/posts/a-successful-git-branching-model/). 

Gitflow organizes development using a series of branches with strict functions:

develop: This is the main development trunk. All code development uses this branch for syncing and coordinating. Updates to the develop branch can only be performed by a code manager after the code has been approved by a team of assigned reviewers. 

master: This is the branch that is the mature part of the development. It is the one that will be either released to the public or put in operations. It is updated much less frequently than the develop branch. It follows a strict testing protocol before it is updated. Updates to master can only be done by the code manager after all the tests have been completed and approved by assigned reviewers.

feature: These are the branches where developers work. They are always created off of the develop branch to explore new ideas. 

release: This branch is created once code is ready to be “frozen” for a) release to the community or b) transition to operations. A release branch is where detailed exhaustive testing happens and bugs are fixed. This branch keeps getting merged back to develop to ensure that bug fixes get back to the main development trunk. 

hotfix: This is a bugfix branch that is only created from the master. This is to address immediate fixes that were overlooked in the testing process. 

