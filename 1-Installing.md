### Pre-requirements

* Visual Studio 2013/2015/Community;
* Admin access to an instance of AX 2012 to setup the AIF Inbound ports;
* Admin access to the VM running the AOS to open the firewall ports (if required);
* Azure subscription for cloud deployment (if required).


### Steps:

1. Download the source code to a local repository;
2. Open the project on Visual Studio and configure/update the service references pointing to your AOS/Port;
3. Rebuild the project to download the external packages automatically.

**Note**: This sample utilizes the `ExpenseServices` and `UserSessionServices`. Check if both are deployed and enabled on AIF Inbound ports before configure the service reference.


### Setup

Open the `Web.Config` file using the following parameters to setup a pre-defined user (when required). If not specified, the credentials must be passed via request header.

> `    <appSettings>`  
> `        <add key="API_CONFIG_SINGLEUSER" value="1" />`  
> `        <add key="API_LOGIN_DOMAIN" value="" />`  
> `        <add key="API_LOGIN_NAME" value="" />`  
> `        <add key="API_LOGIN_PASSWORD" value="" />`  
> `        <add key="API_LOGIN_COMPANY" value="" />`  
> `    </appSettings>`  

`API_CONFIG_SINGLEUSER`  
Valid values: "1", "0" or "True" to enable. Blank to disable.  

`API_LOGIN_DOMAIN`, `API_LOGIN_NAME` and `API_LOGIN_PASSWORD`  
User credentials to be used to connect into AX.

`API_LOGIN_COMPANY`  
AX company to be used on all requests. If not specified, the default user company will be used instead.

### Deployment

The deployment can be done on IIS, IIS Express or as an Azure web application.

**Note:** If you deploy on Azure you can access an AOS running on any Azure VM or access your on-premises AOS via VPN or enabling the Hybrid Connection between your web application and the AOS server. More instructions here:

* [Hybrid Connections overview](https://azure.microsoft.com/en-us/documentation/articles/integration-hybrid-connection-overview/)  
* [Access on-premises resources using hybrid connections in Azure App Service](https://azure.microsoft.com/en-us/documentation/articles/web-sites-hybrid-connection-get-started/)  
* [Create a resource manager VNet with a Site-to-Site VPN connection using the Azure Portal](https://azure.microsoft.com/en-us/documentation/articles/vpn-gateway-howto-site-to-site-resource-manager-portal/)