This section will explain the main workflows of the project focusing on the functionality of each flow and it's steps.
Before going in depth into each flow we must understand what is CI and it's domain in a development process, more precisely in the development of KOT.

## CI in KOT
Continuous integration could be briefly defined as a practice were the code will be integrated **automatically** as frequently as possible in a software project.
In order to achieve this a set of automated sub-processes have to be created to validate the functionality of the code in terms of quality following a set of rules that have been previously defined. **This is the first step in a continuous development process.**

### CI steps
In this project the automation domain will cover the following steps:

* **Source control:**
This is our first step in our automation process and it acts as a trigger for the following steps in the development process. This step starts right after one of the developers integrate changes in the repository and its basically in charge of storing and managing the source code.
After a change has been pushed this step will create a series of automated jobs using the GitHub actions service that will be in charge of validate the quality of the code in order to be able to accept those changes in the main repository and setup a release candidate of the project.

* **Building:**
In this step a build of the project will be automatically created in order to check possible coding errors and have an executable runner of the code in order to proceed with the integration of the new changes in the project.
In case the build is broken after the changes they will be rejected and the developer and will have to fix the problems and start the automated processes all over again in order to prevent broken builds in the release or production environment.

* **Testing:**
After the building process has been completed successfully it doesn't mean that the code is ready to be released because it could contain bugs that can break functionalities, in order to prevent that this step runs a series of automated tests will be executed to validate that the code is still functional after the new changes have been implemented.
In case the tests execution finishes with error the changes will be rejected and a fix must be implemented by the developer before proceeding with the next steps.

* **Report:**
Once the building and testing processes are done the pipeline will generate some reports that will grate the overall quality of the project based on good programming practices, code coverage, security, etc.
If the project doesn't meet the requirements defined for each report the changes can be rejected in order to prevent security issues or decrease the quality of the code below the thresholds defined by the team (and the PO) in charge of the project.

* **Release:** 
After all the previous requirements have been successfully passed the project will prepare the assets for the new release candidate in order to proceed with the rest of the steps in the development process.

## Development flow:
This flow is the main process of the project and its executed after new changes have been pushed into the source control.
The domain of this process will only cover the steps related to the code implementation into the code versioning service, in this case GitHub. The reason for this is to separate the coding processes from the release and packaging processes that have been implemented in the project. _They will also be covered in this article on their own section_

![](https://i.imgur.com/RZuvmDb.png)

## NuGet packaging flow:
This flow is the continuation of the project main process and its executed after the development flow has successfully been completed and its in charge of the creation and the publish of a NuGet package with the new changes that have been integrated in the code.

![](https://i.imgur.com/4oLV4oJ.png)

## Docker image flow:

This flow is triggered after a change occurs in the main branch and will basically build and push a functional docker image of the KOT project to docker hub. It is a completely independent pipeline and it'll run on a self hosted runner of GitHub actions.

![](https://i.imgur.com/fR20d8N.png)

## Dev server deploy flow:

This flow is triggered as a secondary job in the main pipeline and will deploy a KOT docker image in the development server. This server consist on a virtual machine hosting docker using the EC2 service from AWS.

![](https://i.imgur.com/y0wIk13.png)







