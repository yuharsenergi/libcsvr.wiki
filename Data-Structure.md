# 1. csvrServer_t 
This structure will be used for libcsvr runtime process. The structure is explained below :
* The server main socket descriptor will be saved in the `(int)server->sockfd`.
* The server name will be defined in the `(char*)server->serverName` pointer. The default server name is `libcsvr-X.X` as `X.X` is current libcsvr verion. The user can change this server name manually by calling `csvrSetCustomServerName(server, "your-server-name")` function. The function accepts va_list type argument.
* The server port will be saved in the `server->port` as `uint16_t` variable.
* The `server->path` is a `struct csvrPathUrl_t *` linked list type object structure which will be used if the user starts the server as asynchronous type server. The user can define its own URI path by calling `csvrAddPath()` function. In synchronous mode, this variable means nothing.

# 2. csvrRequest_t 
This structure will be used to dumped the incoming HTTP request payload.  
The payload then will be parsed into these variables :
* The full HTTP payload (header+body if any) will be dumped in the `(char*)request->message` pointer.  
* The header payload only will be dumped in the `(char*)request->header` pointer.
* The body payload only (if any, e.g. from a POST request) will be dumped in the `(char*)request->header` pointer.
* The HTTP request type will be dumped in the `request->type` variable and can be checked by referring the `csvrRequestType_e` enumeration. 
* If the request is a POST type request, then the header `content-type` can be checked in the `request->contentType` as `csvrContentType_e` enumeration, and the `content-length` in the `request->contentLength` as 32 bits (int - 4 bytes) variable. In current `libcsvr-1.0` only support POST, GET, DELETE, HEAD, and PUT.
* The header `connection-type` will be dumped in `request->connectionType` as `csvrConnectionType_e` enumeration.
* The client address can be checked in the `(char*)request->clientAddress` pointer.
* The HTTP request path can be checked in the `(char*)request->path` pointer.
* The HTTP request HTTP version will be dumped as `csvrHttpVersion_e` enumeration in the `request->httpVersion`. In current `libcsvr-1.0` only support HTTP Version 1.0 and 1.1.