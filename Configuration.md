1. [Technologies and Tools](#technologies-and-tools)
2. [Branching Strategy](#branching-strategy)
3. [Virtual Machine Setup](#virtual-machine-setup)
5. [Runners](#runners)

## Technologies and Tools

**Development**
- SOURCE-CODE EDITOR: [_VS Code_](https://code.visualstudio.com) 
- LANGUAGE: [_C#_](https://code.visualstudio.com/docs/languages/csharp)
- FRAMEWORK: [_.NET 6.0_](https://dotnet.microsoft.com/es-es/)
- VERSION CONTROL SYSTEM: [_Git_](https://git-scm.com)
- VERSION CONTROL PLATFORM: [_GitHub_](https://github.com)
- REST API FRAMEWORK: [_ASP.NET Web API_](https://dotnet.microsoft.com/en-us/apps/aspnet/apis)
- UNIT TESTING: [_xUnit_](https://xunit.net)
- API TESTING: [_Postman_](https://www.postman.com)
- MOCKING LIBRARY: Moq
- DATABASE: [_Mongo DB and Mongo DB Compass_](https://www.nuget.org)
 
**Operations** 
- VIRTUALIZATION SOFTWARE: [_Virtual Box_](https://www.virtualbox.org)
- VIRTUAL MACHINE MANAGER: [_Vagrant_](https://www.vagrantup.com)
- IMAGE CONTENARAIZER: [_Docker Hub_](https://hub.docker.com)
- CODE QUALITY SCANNER: [_Sonar Qube_](https://www.sonarsource.com/products/sonarcloud/?gads_campaign=SC-Class07-Brand&gads_ad_group=SonarCloud&gads_keyword=sonarcloud%20analysis&gclid=Cj0KCQiAtbqdBhDvARIsAGYnXBOVX_C1103BALIpY76S7c5WpB5Aj6WCpc3WUHPrKHRn36Sk5KTAHl0aAskuEALw_wcB) 
- PACKAGE MANAGER: [_Nuget_](https://www.nuget.org)
- SELF-HOSTED RUNNER: [_Github Runners_](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners)
- SERVER: AWS

## Branching Strategy
![github flow](https://i0.wp.com/build5nines.com/wp-content/uploads/2018/01/GitHub-Flow.png?fit=900%2C310&ssl=1)
<br>

We decided to use the [_GitHub Flow_](https://docs.github.com/en/get-started/quickstart/github-flow) branching strategy because we needed  a simple workflow that allows a small team like ours to manage our work and our development process. As the application doesn't require to support  multiple versions, this flow is a perfect fit for our needs. 
 
In this strategy, we started off with the main branch that contains our production code. 
 
Our developers create feature branches that should contain work on new features or bug fixes and that will be merged back into the main branch when the work is finished and properly reviewed. Once they are merged, these features branches will be deleted from the repository. 
 
The main idea behind this model is keeping the main code in a constant deployable state and support continuous integration and continuous delivery processes.


## Virtual Machine Setup
![](https://phoenixnap.com/blog/wp-content/uploads/2021/08/benefits-of-virtualization.png)
<br>
Virtual machines allow a team to build, test, and deploy code within simulated environments without wasting computing resources. The benefits of virtualization include: More agility, flexibility, and scalability during development. For our project we are configuring Ubuntu in our VM.

- Prerequisites:
1. Download and install the latest version of [VirtualBox](https://www.virtualbox.org/). 
2. Download and install [Vagrant](http://www.vagrantup.com/).

- Create your VM
1. Create a directory on your host. It will hold files that are automatically shared between your host and VM.
2. Download the Vagrantfile used for this project [_here_](https://github.com/BC-LT-AT-FS-02/kot-gh-self-hosted-runner) and save it in this directory.
3. Open a new terminal and change into the directory with the Vagrant file. Then, type this command to create (and start) your VM:
```
vagrant up
```
The first time it runs it will create the VM from scratch, which takes some time. (The same command will be used to restart an existing VM that has been previously stopped; that will be much faster.)
4. To log into your VM run: 
```
vagrant ssh
```
5. To stop the VM:
```
vagrant halt
```

## Runners
![](https://res.cloudinary.com/practicaldev/image/fetch/s--AooPIzT9--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://dev-to-uploads.s3.amazonaws.com/i/8se40pvo751as9a9vef1.png)

A runner is a tool or program that is used to execute a specific task or set of tasks. Runners are commonly used in continuous integration and continuous delivery (CI/CD) workflows to automate the building, testing, and deployment of code.

In this project, we're using runners to execute tasks for our GitHub repository linked to the GitHub Actions workflow we have configured. The runners will be asked to do the actions listed in the workflow files when a workflow is activated. The tasks will then be carried out by the runners, who will also supply the input and output required for each stage of the workflow.

We used two types of runners:
 
**GitHub runner** <br>
Enables you to carry out operations like creating and testing code. As long as the repository is linked to a GitHub Actions workflow, you can use the GitHub runner to carry out actions for any GitHub repository to which you have access.

**Self-hosted Runner** <br>
It allows you to run your GitHub Actions workflows on your own infrastructure, rather than on the shared runner infrastructure provided by GitHub. The benefit of using this tool is to be able to run your workflows on a specific platform or environment having more control over the resources used to run them. In our case, we are using the self-hosted runners to run the docker build-image workflow.

To set up your self-hosted runner, you will need to install the GitHub Actions runner software on the virtual machine previously created. Once the runner software is installed, you can register the runner with your GitHub repository using a token. These steps are defined in the [_Vagrantfile_](https://github.com/BC-LT-AT-FS-02/kot-gh-self-hosted-runner/blob/main/Vagrantfile) used for this project.

Follow these steps to create your runner:
1. Clone this [_repository_](https://github.com/BC-LT-AT-FS-02/kot-gh-self-hosted-runner) in your VM.
2. Run docker-compose installation for vagrant in your local pc
```
vagrant plugin install vagrant-docker-compose
```
3. Replace the environment variables inside 'kot-gh-self-hosted-runner.sh' file located in the cloned repository.
Replace the <RUNNER_TOKEN> using the token provided by Github Self-hosted runner (within Configure step): https://github.com/BC-LT-AT-FS-02/king-of-tokyo-webapi-team1/settings/actions/runners/new?arch=x64&os=linux 
Replace the <YOUR_TEAM>-<YOUR_NAME> variables according to your information.
4. Reload your VM to create the runner.
```
vagrant reload --provision
```

Once the runner is registered, you can use it to run your workflows by specifying the runner in the workflow configuration [_files_](https://github.com/BC-LT-AT-FS-02/king-of-tokyo-webapi-team2/tree/main/.github/workflows). 
```
runs-on: self-hosted
```
The runner will download the necessary code and dependencies for the workflow, and then execute the steps defined in the workflow.

You can also set up multiple runners to run your workflows in parallel, which can be useful for speeding up the execution of your workflows. For this project, each team member should have his own runner created in the repository.

To see the workflows configured this project, please visit the [_Workflow Overview_](https://github.com/BC-LT-AT-FS-02/king-of-tokyo-webapi-team2/wiki/Workflow-overview) section.
