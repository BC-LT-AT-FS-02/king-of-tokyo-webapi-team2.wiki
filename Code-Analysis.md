# SonarCloud

1. [Definition](#definition)
2. [Scanners](#scanners)
3. [How the scanners work](#scanners-work)
4. [Prerequisites for scanners](#prerequisites)
5. [Steps](#steps)
6. [Installation: .NET Core Global Tool](#installation)

## Definition
The SonarScanner for .NET is the recommended way to launch an analysis for projects using the msbuild or dotnet build tools. It is the result of a collaboration between SonarSource and Microsoft. 
## Scanners
In SonarCloud terminology, a scanner is the piece of software that performs the actual analysis on your code. 

Typically, a scanner is configured to work as part of your build pipeline. SonarSource provides different versions of the SonarScanner tool for different set-ups. 
## How the scanners work
When the scanner is invoked it executes the analysis on the code and sends the results back up to SonarCloud, where they are processed, stored, and displayed in the SonarCloud interface. 
<img width="918" alt="Captura de Pantalla 2023-01-03 a la(s) 14 05 10" src="https://user-images.githubusercontent.com/101685121/210405396-6f990c93-b49f-4f4f-851d-505528c83466.png">

## Prerequisites for scanners
- Java 11 or greater 
The SDK corresponding to your build system:
- .NET Framework v4.6- either Build Tools for Visual Studio 2015 Update 3 or the Build Tools for Visual Studio 2017 
- .NET Core SDK 2.0 and above (for .NET Core version of the scanner or if you plan to use .NET Core Global Tool 
## Steps
1. Create an account 
2. Create an organization 
3. Create a project, all projects are public in a free account 
4. Set Organization and Project keys  
5. The Analysis Method selected for KOT project is manually 

KOT project is under sonar way, applying more than 260 rules.
## Installation: .NET Core Global Tool
```
dotnet tool install --global dotnet-sonarscanner 
```
.NET Core Global Tool is available from .NET Core 2.1+ 