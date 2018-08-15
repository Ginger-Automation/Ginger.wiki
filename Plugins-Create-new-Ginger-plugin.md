# Create new Ginger Plugin

In visual Studio Create a new project

<img src="./Images/Plugins/CreateNewProject.png">

Right Click on the solution and click add to source control

the output window should look like:

<img src="./Images/Plugins/AddToSourceControlOutput.png">

click 'GitHub' Publish tab 

<img src="./Images/Plugins/PublishToGitHub.png">

You should see

<img src="./Images/Plugins/RepoCreated.png">

The new repository is now public on GitHub!

# Creating the Plugin

Add Nuget Ginger.Plugin.Core

<img src="./Images/Plugins/AddGingerPluginCore.png">

Add Service Class

<img src="./Images/Plugins/AddGingerPluginCore.png">

AddServiceClass.png

Set assembly name
Must end with .GingerPlugin.dll
Example PACT.GingerPlugin.dll
 
Add Test project .NET Core MSTest

<img src="./Images/Plugins/AddTestProject.png">

Set project properties

<img src="./Images/Plugins/SetProjectProperties.png">

Build

Add ref to the plugin

AppVeyor – configure build
Add license
Pack

Adding UI
Add Ui project

<img src="./Images/Plugins/AddUIProject.png">

# Create Ginger.PluginPackage.json
Each Plugin package must have Ginger.PluginPackage.json in the root folder
```
{"Id":"GingerOfficePlugin","Version":"1.0.0"}
```

