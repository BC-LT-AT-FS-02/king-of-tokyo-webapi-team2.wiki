## Table of Contents
* [Technologies and Tools](#technologies-and-tools)
* [Branching Strategy](#branching-strategy)
* [Virtual Machine Setup](#virtual-machine-setup)

## Technologies and Tools

**Development**
- SOURCE-CODE EDITOR: VS Code 
- LANGUAGE: C# 
- FRAMEWORK: .NET 6.0 
- VERSION CONTROL SYSTEM: Git 
- VERSION CONTROL PLATFORM: GitHub 
- REST API FRAMEWORK: ASP.NET Web API 
- UNIT TESTING: xUnit 
- API TESTING: Postman 
- MOCKING LIBRARY: Moq 
- DATABASE: Mongo DB and Mongo DB Compass 
 
**Operations** 
- VIRTUALIZATION SOFTWARE: Virtual Box 
- VIRTUAL MACHINE MANAGER: Vagrant 
- IMAGE CONTENARAIZER: Docker Hub 
- CODE QUALITY SCANNER: Sonar Qube 
- PACKAGE MANAGER: Nuget 
- SELF-HOSTED RUNNER: Github Runners 
- SERVER: AWS

## Branching Strategy
We decided to use the GitHub Flow branching strategy because we needed  a simple workflow that allows a small team like ours to manage our work and our development process. As the application doesn't require to support  multiple versions, this flow is a perfect fit for our needs. 
 
In this strategy, we started off with the main branch that contains our production code. 
 
Our developers create feature branches that should contain work on new features or bug fixes and that will be merged back into the main branch when the work is finished and properly reviewed. Once they are merged, these features branches will be deleted from the repository. 
 
The main idea behind this model is keeping the main code in a constant deployable state and support continuous integration and continuous delivery processes.

## Virtual Machine Setup
- Prerequisites:
1. Download and install the latest version of [VirtualBox](https://www.virtualbox.org/). 
2. Download and install [Vagrant](http://www.vagrantup.com/).
