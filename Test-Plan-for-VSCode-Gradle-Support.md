## Test Plan for Gradle Support in VSCode Functions Extension

### 1 User could create gradle project with VSCode Function extension

#### Precondition
- Extension installed
- Gradle bin folder was added to `PATH`

#### Test Steps
1. Execute Command : Azure Functions: Create New Project
    * Case 1: Press `F1`, Choose `Azure Functions: Create New Project`
    * Case 2: Switch to Azure Tool Window, Click `Create New Project...` in Functions view
1. Select folder to create new project
1. Choose `Java` as Function language
1. Choose `Gradle` as project build tool
    * Please also verify `Maven` could work with default cases
1. Choose java version
    * Please verify both `Java 8` and `Java 11`, `Java 11` was supported only within Function core tools ~3
1. Set `groupId`, `artifactId`, `version`,`packageName`,`appName`
1. Choose template for project first function and set all required patameters

#### Expected Result
1. VSCode will open generated function after project creation
1. Test cases could run successfully without network connection
1. Generated project could run and deploy, see case #4, #5
1. Function could shown in Function explorer
    ![image](https://user-images.githubusercontent.com/12445236/129126495-d4e0963b-c2df-46a7-bcff-d793861fe240.png)
1. Triggers could be listed after run build task
    ![image](https://user-images.githubusercontent.com/12445236/129126542-b18f6e8c-9389-4be2-a85d-9e831438ccc7.png)

### 2 User could import existing gradle project

#### Precondition
- Extension installed
- Gradle bin folder was added to `PATH`
- Project was not initialized by VSCode
    * Please delete .vscode folder first if exists

#### Test Steps
1. Open existing gradle Function project with VSCode
1. Press `F1` and execute command `Azure Functions: Initialize Project for Use with VSCode...`
    1. If both `pom.xml` and `build.gradle`, extension should ask the build tool to use

#### Expected Result
1. VSCode configuration was generated in `.vscode `
    - `settings.json`
        ```
        "configurations": [
        {
            "name": "Attach to Java Functions",
            "type": "java",
            "request": "attach",
            "hostName": "127.0.0.1",
            "port": 5005,
            "preLaunchTask": "func: host start"
        }
        ]
        ```
    - `task.json`
        - "azureFunctions.javaBuildTool": "gradle"
        - "azureFunctions.projectLanguage": "Java"
        - "azureFunctions.deploySubpath": "build/azure-functions/${FUNCTION_APP_NAME}",
    - `launch.json`
        ```
        {
			"type": "func",
			"command": "host start",
			"problemMatcher": "$func-java-watch",
			"isBackground": true,
			"options": {
				"cwd": "${workspaceFolder}/build/azure-functions/vscode-gradle-5-1628494420582"
			},
			"dependsOn": "package (functions)"
		},
		{
			"label": "package (functions)",
			"command": "gradle azureFunctionsPackage",
			"type": "shell",
			"group": {
				"kind": "build",
				"isDefault": true
			}
		}
        ```
        Please verify the command for `package (functions)`
1. Generated project could run and deploy, see case #4, #5
1. Function could shown in Function explorer like case #1
1. Test cases could run successfully without network connection

### 3 Users could generate new Function for gradle project
#### Precondition
- Extension installed
- Gradle bin folder was added to `PATH`
- Function project has been initialized in VSCode

### Test Steps
1. Create new Function by template
    1. Press `F1` and execute command `Azure Functions: Create Function...`
    1. Switch to Azure Tool Window, Click `Create Function...` in Functions view
1. Choose template for Function and set all required patameters

#### Expected Result
1. VSCode will open generated function after project creation
1. Generated project could run and deploy, see case #4, #5
1. Test cases could run successfully without network connection

### 4 Users could run gradle project within VSCode
#### Precondition
- Extension installed
- Gradle bin folder was added to `PATH`
- Function project has been initialized in VSCode

### Test Steps
1. Press `F5` directly or click correspond command in `Run` menu

#### Expected Result
1. VSCode will package project with gradle plugin and run
1. Triggers could be trigged locally
1. VSCode will attach to running function host

### 5 Users could deploy gradle project to Azure

#### Precondition
- Extension installed
- Gradle bin folder was added to `PATH`
- Function project has been initialized in VSCode
### Test Steps
1. Press `F1` and choose `Deploy to FunctionApp...` or click `Deploy to FunctionApp...` in Function view of Azure
#### Expected Result
1. Function will be deployed to Azure and triggers in project should work after deployment

### Notes:
- No need to verify all template in each case, just make sure all templates are covered
- Please verify extension should prompt correct error message if gradle was not installed or in class path
