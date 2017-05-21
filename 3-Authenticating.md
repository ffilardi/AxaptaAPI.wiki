### Authorization header

If your are not using a default user credential on `Web.Config` file (see [Installing](https://github.com/ffilardi/axaptaapi/wiki/1-Installing)), you must send it via request header (Basic Auth). The username must include the domain. E.g.:

**Postman Request**  
![Postman request](https://axapta.blob.core.windows.net/web/Postman-Request.jpg)

**HTTP Request Header**  
> GET /user HTTP/1.1  
> Host: localhost:44300  
> Authorization: Basic Q09OVE9TT1xhZG1pbjpwYXNzQHdvcmQx  