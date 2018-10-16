## Prerequisites
* VS Code https://code.visualstudio.com/download
* JDK 1.8+ http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* Maven 3.0+ https://maven.apache.org/download.cgi
* Newest .Net Core SDK https://www.microsoft.com/net/download/windows
* Node 8.0+ https://nodejs.org
* Azure Functions Core Tool https://www.npmjs.com/package/azure-functions-core-tools
* VS Code extensions
    - Azure Account - ms-vscode.azure-account
    - Debugger for Java - vscjava.vscode-java-debug
    - Language Support for Java - redhat.java
### CI build for vscode-azurefunction extension
https://vscjavaci.cloudapp.net/job/vscode-azurefunctions.vsix/

## Test Cases
### Create Java Function Project
![](https://github.com/Flanker32/vscode-azurefunctions/blob/testplan/docs/resources/CreateFunctionProject.gif)
#### Steps
1. Click Create Function Project shortcut
2. Select target folder
3. Select Java as the target language
4. Fill the parameters for Maven archetype

### Add Java Function
![](https://github.com/Flanker32/vscode-azurefunctions/blob/testplan/docs/resources/AddJavaFunction.gif)
#### Steps
1. Click Add Function shortcut
    * Including HTTP Trigger,Blob Trigger,Queue Trigger,Timer Trigger,Event Grid Trigger,Event Hub Trigger,Cosmos DB Trigger,Service Bus Queue Trigger,Service Bus Topic Trigger 
1. Select project folder
1. Select function type
1. Fill the parameters for this function type



### Debug Java Function Locally
![](https://github.com/Flanker32/vscode-azurefunctions/blob/testplan/docs/resources/Debug%20Java%20Function%20locally.gif)
#### Steps
1. Set a break point
1. Hit F5
1. When debug is attached, try to trigger the function
    1. For example, to trigger a http trigger, use curl to send a request to the function endpoint

### Deploy Java Function Project
![](https://github.com/Flanker32/vscode-azurefunctions/blob/testplan/docs/resources/Deploy%20Java%20Function%20Project.gif)
#### Steps
1. Click deploy Function shortcut
1. Select project folder
1. Select several settings according to the prompt hint
1. After deploy completed, try to trigger the function
