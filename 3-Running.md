

### Service endpoints

There are two controllers available on this sample project. For the `UserSession` controller, there are only one endpoint to be called using GET action:

> https://\<_your-webapp-url:port_\>/user

`GET` https://localhost:44300/user

For **`Expense`** controller, there are a few more options using different actions (GET, PUT, DELETE, POST).

> https://\<_your-webapp-url:port_\>/expense/  
> https://\<_your-webapp-url:port_\>/expense/{id}  
> https://\<_your-webapp-url:port_\>/expense/{id}/submit  

`GET` https://localhost:44300/expense/000023

### Company specific data

When calling an endpoint that retrieves company specific data, the default company setup for the current user is used. To select another company you should include the query parameter `company=<id>` in the URL. This works automatically for any operation on any available resource.

`GET` https://localhost:44300/customers?company=USRT

**Note:** When calling from a browser you may want to force the results to be displayed as XML or JSON. This is possible using the parameter `type` in the URL, adding `type=JSON` or `type=XML`.

`GET` https://localhost:44300/user?type=JSON

For detailed information check **Swagger** real-time documentation below.  


### Real-time documentation

AxaptaAPI uses [Swagger](http://swagger.io/) for interactive documentation and client SDK generation. To access it just open the address:

> https://\<_your-webapp-url:port_\>/swagger

![Swagger](https://axapta.blob.core.windows.net/web/Swagger.jpg)

It's possible to verify the endpoints, response schema, parameters and try it any of the endpoint specifying your own parameters/body.