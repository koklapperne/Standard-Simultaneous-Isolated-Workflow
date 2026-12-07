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
All work done in gitBash must take place within the master folder of the project on the local pc  
