## Concept
The purpose of this workflow is to introduce a simple three stage simultaneus workflow to illustrate isolated collaboration on a shared project.  
The workflow is based on four fundamental principles:  
Simultaneous development:   
Multiple contributors can work on the project at the same time.    
  
Isolated responsibility:   
Each contributor works within a dedicated and logically independent part of the project.    
  
Controlled integration:  
Completed topics are reviewed and integrated into the develop branch under the authority of an integrator.  
IMPORTANT! In this example the integrator must have a unique GitHub account. 
  
Controlled release:   
The integrated development version is tested and approved before being merged into the master branch under the authority of a release manager.  
IMPORTANT! In this example the release manager must have a unique GitHub account.
  
IMPORTANT! Development is simultaneous and isolated. Integration and release are sequential and centrally controlled.  

master:  
Contains the production version and must only be updated through merges from the develop branch. Megerging from develop in to master
can only be done by the integrator.

develop:  
Serves as an integration branch for completed topics and must only be updated through merges from individual. The integrator controls
develop through pull request to merge module branches. 

module:  
Simultaneous work can be done in isolated modules. In this example isolation is achived by module specific folders. There are three modules:
moduleA, moduleB and moduleC. A contributor is assigned to each module.   

## Creating remote master repository on GitHub  
This is done by the release manager. Not a part of this tutorial. Follow tutorial on creating a remote master repository on GitHub.  

## Creating local master repository
This is done by the release manager. Not a part of this tutorial. Follow tutorial on creating a local master repository on GitHub.    

## Changing to the local repository  
Change to the location of the local repository. Notice that gitBash uses Linux style syntax  
```
cd "/C/Users/local user/Desktop/Udvikling/GitTutorial/Standard-Simultaneous-Isolated-Workflow"
```
IMPORTANT!
All work done in gitBash must take place within the top folder of the project on the local pc.   

## Creating a develop branches    
IMPORTANT! This is done by the release manager of the project.  

```
git pull --ff-only origin master
git switch -c develop
git push -u origin develop
```
-- ff stands for fast forward  
git pull --ff-only origin master — ensures that local master is synchronized with GitHub  
git switch -c develop — creates the local develop branch from master and switches to it  
git push -u origin develop — creates the remote develop branch and establishes upstream tracking. 

## Creating a module branch
This is where the actual work is done. In this example, development takes place simultaneously and in isolation.  
Isolation is achieved through module-specific folders and dedicated module branches.  
IMPORTANT! The module branches are created by the integrator of the project.    
This is where the actual development work is carried out. In this example, development takes place simultaneously and in isolation.
Isolation is achieved through module-specific folders and dedicated module branches.
Ensure that the working tree is clean before proceeding.
```
git switch develop
git pull --ff-only origin develop

git branch moduleA
git branch moduleB
git branch moduleC

git push -u origin moduleA
git push -u origin moduleB
git push -u origin moduleC
git push -u origin moduleA moduleB moduleC
```
git switch develop — switches to the develop branch.   
git pull --ff-only origin develop — synchronizes the local develop branch with GitHub.    
git branch moduleA — creates the moduleA branch without switching to it.  
git branch moduleB — creates the moduleB branch without switching to it.  
git branch moduleC — creates the moduleC branch without switching to it.  
git push -u origin moduleA moduleB moduleC — creates the corresponding remote branches and establishes upstream tracking.  

## Inviting contributors  
IMPORTANT! This is done remotely on GitHub by the repository owner. This is usually also the integrator and the release manager  
IMPORTANT! Each contributor MUST have their own GitHub account.  
To invite a contributor:  
Open the project repository on GitHub.  
Select Settings.  
Select Collaborators under Access.  
Select Add people.  
Enter the contributor's GitHub username.  
Send the invitation.  
The contributor must accept the invitation before development work can begin.
IMPORTANT! If the contributor does not have a GitHub account the invite can be send via email. This email will prompt the contributor to create a GitHub account
After accepting the invitation, the contributor has write access to the shared repository and can clone the project, work on the assigned module branch, commit and push changes, and create pull requests.  
IMPORTANT! Contributors must only perform development work within their assigned module folder and on their corresponding module branch.  
Contributors must not directly modify the master or develop branches. These are NOT enforced rules!  

## Cloning by a contributer
When the contributor has accepted the invitation, it is possible to clone the the shared remote repository to the local pc.
This is done by a Git client like Git For Windows: Git Bash or GitHub Desktop For Windows. The client must be installed on the local pc
IMPORTANT! This tutorial is based on GitBash
```
cd "/C/Users/localUser/Desktop/Development/GitTutorial/"
git clone https://github.com/koklapperne/Standard-Simultaneous-Isolated-Workflow.git
cd Standard-Simultaneous-Isolated-Workflow
```
cd — changes to the desired target folder on the local computer.
git clone — creates a local project folder and retrieves the project files and commit history from GitHub.
cd Standard-Simultaneous-Isolated-Workflow — enters the local repository folder.

## Changing to the assigned module branch
The contributor must manually change to the asisigned module branch. This is crusial for the workflow. In this example the contributor is assigned to moduleA.
```
git checkout moduleA
git pull --ff-only
```
git checkout moduleA — creates a local tracking branch if required and switches to it.  
git pull --ff-only — synchronizes the local moduleA branch with GitHub without creating a merge commit.  

## Work in the assigned module branch
The contributor is now ready to work in the assigned module branch.  The standard workflow is:
```
git pull --ff-only
git add -A
git commit -m "Work done on moduleA"
git push
```
git pull --ff-only — synchronizes the local moduleA branch with GitHub without creating a merge commit, just to be sure.  
git add -A — stages all local file changes.    
git commit -m "Work done on moduleA" — commits the staged changes locally.  
git push — transfers the commits to GitHub.  
This is the local work cycle for the contributor.  
IMPORTANT! The contributor must take great care only to work in the module specific folder. This crusial!  

## Create a pull request from a module branch in to develop branch.    
When development on a module branch has reached a sufficiently stable and tested state, the contributor can decide that the module is ready for integration into the develop branch.
This is achieved by creating a pull request on GitHub and requesting a review from the Integrator.  
The Integrator reviews the proposed changes and can approve the pull request, request further changes or reject it.  

Create a pull request to develop:  
IMPORTANT! This is done by the contrbutor on GitHub.      
Open the shared Standard-Simultaneous-Isolated-Workflow repository.  
Select Pull requests.  
Select New pull request.  
Select develop as the base branch.  
Select moduleA as the compare branch.  
Select Create pull request.  
Enter a title and description of the completed development.  
Select the Integrator under Reviewers.  
Submit the pull request.  

## Integrator evaluates the module branch 
The integrator needs to evaluate the module branch before merging it to develop. This is done on the integrators local pc by changing to the relevant module brach and pull the changes.
In this example moduleA needs to be evaluated. 
```
git checkout moduleA
git pull --ff-only
```
git checkout moduleA — changes to the moduleA branch.  
git pull --ff-only — synchronizes the local moduleA branch with GitHub without creating a merge commit.  
The integrator can now see all changes made by the contributor and submit it to relevant testing and review

## Integrator merges the module branch into develop.  
After successful testing and review the integrator is ready to merge the module branch in to develop.
IMPORTANT! Only the Integrator is authorized to merge module branches into develop. 
IMPORTANT! The merge is performed remotely on GitHub.  

Merge moduleA branch in to develop branch:  
Open the corresponding pull request on GitHub.  
Approve the pull request.  
Select Create a merge commit as the merge method.  
Select Merge pull request and confirm the merge.  

## Synchronizing module branches with develop
When a module branch has been successfully merged into develop, the integrator and contributors should synchronize their active module branches with develop.
This ensures that all contributors have access to the latest integrated version of the project while retaining their individual development work.
IMPORTANT! Synchronization must be performed from develop into the individual module branches, not the other way around. This is crusial!  
After the merge has been successfully completed on GitHub, the Integrator must synchronize the develop branch on the local pc.  
```
git checkout develop  
git pull --ff-only  
```
The integrator is now the only one with an updated develop branch. All contributors must now synchronize their branches both remote and local. To archive this the integrator must add a comment to the completed pull request from moduleA brach to develop branch.  
IMPORTANT! This is done remote on GitHub.    
Add a comment to the pull request:   
Open the shared repository on GitHub.  
Select the Pull requests tab.  
Select Closed to display completed pull requests.  
Open the pull request for the merge from moduleA into develop.  
Select the Conversation tab.  
Scroll to the bottom of the page to the Add a comment text box.  
Enter a message: 
All contributors must be informed: @ContributorA @ContributorB @ContributorC are just examples on contributor usernames.  
After reading the message each contributor must synchronize their branch with the changes. This example is for contributor B:  
```
git checkout develop
git pull --ff-only
git checkout moduleB
git pull --ff-only
git merge develop
git push
```
git checkout develop — switches to the local develop branch.  
git pull --ff-only — synchronizes the local develop branch with GitHub without creating a merge commit.  
git checkout moduleB — switches back to the assigned module branch.  
git pull --ff-only — synchronizes the local moduleB branch with GitHub.  
git merge develop — merges the latest integrated changes from develop into the local moduleB branch while retaining the individual development work.  
git push — transfers the updated moduleB branch to GitHub.  
After successful synchronization, development on the moduleB branch can now resume.  
IMPORTANT! Merge conflicts are not included in this tutorial.

## Create a pull request from develop to master
When the develop branch has reached a sufficiently stable and tested state the integrator can decide that develop can be merged with master. This is done the same way as when a module branch is merged with develop branch.
This is achieved by creating a pull request on GitHub and requesting a review from the release manager.

Create a pull request to master:    
IMPORTANT! This is done by the integrator on GitHub.  
Open the shared Standard-Simultaneous-Isolated-Workflow repository.    
Select Pull requests.    
Select New pull request.    
Select master as the base branch.    
Select develop as the compare branch.    
Select Create pull request.    
Enter a title and description of the completed development.    
Select the release manager under Reviewers.    
Submit the pull request.
## Relesase manager evaluates the develop branch 
The release manager needs to evaluate the develop branch before merging it to master. This is done on the release managers local pc by changing to develop branch and pull the changes.
```
git checkout develop
git pull --ff-only
```
git checkout develop — changes to the devel branch.  
git pull --ff-only — synchronizes the local develop branch with GitHub without creating a merge commit.  
The resource manager can now see all changes made in develop and submit it to relevant testing and review.

## Release manager merges the develop branch into master.  
After successful testing and review the release manager is ready to merge the develop branch in to master.  
IMPORTANT! Only the release manager is authorized to merge develop branches into master.  
IMPORTANT! The merge is performed remotely on GitHub.  

Merge develop branch in to master:  
Open the corresponding pull request on GitHub.  
Approve the pull request.  
Select Create a merge commit as the merge method.  
Select Merge pull request and confirm the merge.

## Synchronizing branches with master
When develop branch has been successfully merged into master, everyone should synchronize their active branches.
This ensures that everyone have access to the latest integrated version of the project while retaining their individual development work.
IMPORTANT! Synchronization must be performed from master into the individual branches, not the other way around. This is crusial!  
After the merge has been successfully completed on GitHub, the release mamanager must synchronize the master branch on the local pc.
```
git checkout master  
git pull --ff-only  
```
The release mamanager is now the only one with an updated develop branch. Everyone else must now synchronize their branches both remote and local. To archive this the release mamanger must add a comment to the completed pull request from develop branch to master.  
IMPORTANT! This is done remote on GitHub.    
Add a comment to the pull request:   
Open the shared repository on GitHub.  
Select the Pull requests tab.  
Select Closed to display completed pull requests.  
Open the pull request for the merge from moduleA into develop.  
Select the Conversation tab.  
Scroll to the bottom of the page to the Add a comment text box.  
Enter a message: 
All contributors must be informed: @Integrator, @ContributorA @ContributorB @ContributorC are just examples on usernames.  
After reading the message everyone must synchronize their branch with the changes.  
This example is for the integrator:
```
git checkout master
git pull --ff-only
git checkout develop
git pull --ff-only
git merge master
git push
```
This example is for the moduleA contributor:  
```
git checkout master
git pull --ff-only
git checkout moduleA
git pull --ff-only
git merge master
git push
```
