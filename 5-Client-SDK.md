### Sample console application

Thanks to [Swagger](http://swagger.io/), it's possible to generate the proxy classes automatically.

First step: Create a new console application, name it _ExpenseClient_. Right-click on project, select _Add -> REST API Client_

![Adding REST client](https://axaptaapi.blob.core.windows.net/images/AxaptaAPI_Client-Metadata.PNG)

You can point to your Swagger endpoint URL directly (local or remote), select from an Azure Asset (it will automatically fills the URL for you, in case you're using Azure to host your API) or save the JSON file locally and select it.

To find the Swagger endpoint URL just open the Swagger UI (`https://<your-webapp-url:port>/swagger`) and check the header section:

![Swagger URL](https://axaptaapi.blob.core.windows.net/images/AxaptaAPI_Cient_Swagger-URL.PNG)

It will generate the proxy classes and models and should looks like this:

![Project structure](https://axaptaapi.blob.core.windows.net/images/AxaptaAPI_Client-Project.PNG)

Open the class _Program.cs_ and replace the default code by the following:

![Proxy classes and models](https://axaptaapi.blob.core.windows.net/images/AxaptaAPI_Client-Code.PNG)

Build, run, done.

![Result](https://axaptaapi.blob.core.windows.net/images/AxaptaAPI_Client-Result.PNG)
