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
All work done in gitBash must take place within the master folder of the project on the local pc.   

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
```
This is where the actual development work is carried out. In this example, development takes place simultaneously and in isolation.

Isolation is achieved through module-specific folders and dedicated module branches.

IMPORTANT! The module branches are created by the Integrator of the project.

Ensure that the working tree is clean before proceeding.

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
IMPORTANT! This is done remotely on GitHub by the repository owner. This is usually also the integrator and the Release Manager  
IMPORTANT! Each contributor must have their own GitHub account.  
To invite a contributor:  
Open the project repository on GitHub.  
Select Settings.  
Select Collaborators under Access.  
Select Add people.  
Enter the contributor's GitHub username.  
Send the invitation.  
The contributor must accept the invitation before development work can begin.  
After accepting the invitation, the contributor has write access to the shared repository and can clone the project, work on the assigned module branch, commit and push changes, and create pull requests.  
IMPORTANT! Contributors must only perform development work within their assigned module folder and on their corresponding module branch.  
Contributors must not directly modify the master or develop branches. These are NOT enforced rules!  

## Cloning by a contributer


