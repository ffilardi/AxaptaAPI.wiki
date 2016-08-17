### Service endpoints

There are two controllers available on this sample project. For the **`UserSession`** controller, there are only one endpoint to be called using GET action:

> https://\<_your-webapp-url:port_\>/user

`GET https://localhost:44300/user`

For **`Expense`** controller, there are a few more options using different actions (GET, PUT, DELETE, POST).

> https://\<_your-webapp-url:port_\>/expense/  
> https://\<_your-webapp-url:port_\>/expense/{id}  
> https://\<_your-webapp-url:port_\>/expense/{id}/submit  

`GET https://localhost:44300/expense/000025`

**Note:** When calling from a browser you may want to force the results to be displayed as XML or JSON. This is possible using the parameter `type` in the URL, adding `type=JSON` or `type=XML`.

`GET https://localhost:44300/user?type=JSON`

For detailed information check **Swagger** real-time documentation below.  


### Real-time documentation

AxaptaAPI uses [Swagger](http://swagger.io/) for interactive documentation and client SDK generation. To access it just open the address:

> https://\<_your-webapp-url:port_\>/swagger

![Swagger](https://axapta.blob.core.windows.net/api/images/Swagger.png)

![Swagger Try-it-out](https://axapta.blob.core.windows.net/api/images/Swagger_TryItOut.png)

It's possible to verify the endpoints, response schema, parameters and try it any of the endpoint specifying your own parameters/body.