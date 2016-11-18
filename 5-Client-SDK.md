### Sample console application

Thanks to [Swagger](http://swagger.io/), it's possible to generate the proxy classes automatically.

First step: Create a new console application, name it _ApiConsoleDemo_. Right-click on project, select _Add -> REST API Client_

![Adding REST client](https://axapta.blob.core.windows.net/api/images/AddRESTClient.png)

You can point to your Swagger endpoint URL directly (local or remote), select from an Azure Asset (it will automatically fills the URL for you, in case you're using Azure to host your API) or save the JSON file locally and select it.

To find the Swagger endpoint URL just open the Swagger UI (`https://<your-webapp-url:port>/swagger`) and check the header section:

![Swagger URL](https://axapta.blob.core.windows.net/api/images/Swagger-URL.png)

It will generate the proxy classes and models and will looks like this:

![Project structure](https://axapta.blob.core.windows.net/api/images/Project_Structure.png)

Open the class `Program.cs` and replace the default code by the following:

![Proxy classes and models](https://axapta.blob.core.windows.net/api/images/Program_Code.png)

Build, run, done.

![Output](https://axapta.blob.core.windows.net/api/images/Client_Output.png)
