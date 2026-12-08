## Concept
The purpose of this workflow is to introduce a simple three stage simultaneus workflow to illustrate isolated collaboration on a shared project.  
The workflow is based on four fundamental principles:  
Simultaneous development:   
Multiple contributors can work on the project at the same time.    
  
Isolated responsibility:   
Each contributor works within a dedicated and logically independent part of the project.    
  
Controlled integration:  
Completed topics are reviewed and integrated into the develop branch under the authority of an integrator.  
  
Controlled release:   
The integrated development version is tested and approved before being merged into the master branch under the authority of a Release Manager.  
The Integrator and Release Manager roles can be performed by the same person.    
  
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
Not a part of this tutorial. Follow tutorial on creating a remote master repository on GitHub.  

## Creating local master repository
Not a part of this tutorial. Follow tutorial on creating a local master repository on GitHub.    

## Changing to the local repository  
Change to the location of the local repository. Notice that gitBash uses Linux style syntax  
```
cd "/C/Users/local user/Desktop/Udvikling/GitTutorial/Standard-Simultaneous-Isolated-Workflow"
```
IMPORTANT!
All work done in gitBash must take place within the top folder of the project on the local pc.   

## Creating a develop branches    
IMPORTANT! This is done by the integrator, release manager of the project.  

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
IMPORTANT! The module branches are created by the Integrator of the project.    

This is where the actual development work is carried out. In this example, development takes place simultaneously and in isolation.

Isolation is achieved through module-specific folders and dedicated module branches.

IMPORTANT! The module branches are created by the Integrator of the project.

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
IMPORTANT! The contributor must take great care only to work in the module specific folder.  


## Create a pull request from a module branch in to develop branch:  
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

## Merge module branch in to develop branch
Once approved, the Integrator merges the module branch into develop.  
After successful integration, development work can continue on the module branch, and the cycle can be repeated.  
IMPORTANT! Only the Integrator is authorized to merge module branches into develop. 
IMPORTANT! This is done remotely on GitHub.   
  

## Synchronizing module branches with develop
When a module branch has been successfully merged into develop, contributors should synchronize their active module branches with develop.
This ensures that all contributors have access to the latest integrated version of the project while retaining their individual development work.
IMPORTANT! Synchronization must be performed from develop into the individual module branches, not the other way around.
