This document explains how to replicate the development environment for this project.

### SDKs and Tools

* Install .NET SDK Version 8 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) or through packages in your Linux distribution
* Install git from the official page [GIT](https://git-scm.com/) or through packages in your Linux distribution

### Clone the repository
* Run the following command to clone to your local machine:
   
  `git clone https://github.com/atpugh20/CS690-PetTracker`

### Testing
* Change directories into the solution directory by running `cd PetTracker`

* Run `dotnet test` to start the tests

### Running
* Change directories into the project directory by running `cd PetTracker` twice
* Run the program by running the command `dotnet run`

### Development

This repository is protected, so you cannot directly commit to the main branch. Please follow the following steps to contribute to the project:

* Create a branch
* Make your changes
* Run the tests locally and ensure that they pass
* Commit / Push your branch
* Create a pull request to be reviewed

## Creating a release

* Change directories to the solution directory with `cd PetTracker`
* Run the command `dotnet publish`
* Open an integrated terminal for the directory in PetTracker/bin/release/net8.0
* Run the command `zip -r PetTrackerProject.zip *` to create a zip file of the executables
* Create a new release in GitHub with the new version number and notes
