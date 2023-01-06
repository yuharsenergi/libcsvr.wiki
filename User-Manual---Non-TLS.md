# A. Synchronous Manual Usage
## 1. Initialize libcsvr object

To initialize the server, we must call this function by passing the port which we want to use :
```
csvrServer_t *server = csvrInit(port);
```
The returned `server` pointer will be use for libcsvr internal procedure to accept socket, checking user server configuration, path, etc.
The `server` pointer must be freed by calling `csvrShutdown(server);` after the application finish / user want to stop the server.

## 2. Retrieving the Data

To read the incoming data, you can call this function by passing the `server` and `(csvrRequest_t*)request` object : 
```
csvrRead(server, request);
```
This function will read any incoming request in the opened socket, and parse them into `csvrRequest_t*` data structure.  
* The full payload will be dumped into `request->content` variable.  
* The header payload will be dumped into `request->header` variable.  
* The body payload will be dumped into `request->message` variable if the request is POST type.
You can create your own thread(s) before calling the `csvrJoin()` function and join your own thread(s) after calling this function.

## 3. Sending response
To send the response, set the response first by calling this by passing the `csvrResponse_t*` object pointer as first argument, and the response payload in the 2nd argument :
```
csvrAddContent(response, "{\"status\":\"OK\"}");
```
Then, send the response by calling this by passing the `(csvrRequest_t*)request` and `(csvrResponse_t*)response` object :
```
csvrSendResponse(request, response);
```

4. Finishing client session after read
To finish the client session after point (3) above finish, just simply call this function : 
```
csvrReadFinish(request, response);
```

## 4. Shutdown the server

To stop the server, you can simply call this function by passing the `server` object : 
```
csvrShutdown(server);
```
For detail, you can see the synchronous example source. 

# B. Asynchronous Manual Usage
## 1. Initialize libcsvr object

To start the server, we must call this function by passing the port which we want to use :
```
csvrServer_t *server = csvrInit(port);
```
The returned `server` pointer will be use for libcsvr internal procedure to accept socket, checking user server configuration, path, etc.
The `server` pointer must be freed by calling `csvrShutdown(server);` after the application finish / user want to stop the server.

## 2. Initialize path

The path in this case is the URI path which user want to defined. It's so simple by calling `csvrAddPath()` function.  
It needs 5 arguments :  
1. **Server object** - object pointer which has initialized from `csvrInit()`.
2. **Desired URI path** - The URI path which we want to access/defined.
3. **Path Type** - The type of the path (POST, GET, etc) which has been defined in `csvrRequestType_e` enumeration.
4. **Callback function** - This callback function must be define by user. The libcsvr will attempt to access the function and process the incoming request in this function. The user must defined the procedure in this callback function when libcsvr get any request with this path (and also the correct request type). Otherwise, if this argument set with NULL, libcsvr will response with `404 Not Found` if any incoming request in this path come.
5. **The user data** - The pointer to the user data. This pointer will be passed to the 2nd argument of the `callbackFunction`. 

For example :
* If we want to set path `http://localhost:port/` with `GET` method and the path will be processed in the `callbackFunction` function with user data `userData`, then do this :
```
csvrAddPath(server, "/", csvrTypeGet callbackFunction, userData);
```
* If we want to set path `http://localhost:port/` with `POST` method and the path will be processed in the `callbackFunction` function with user data `userData`, then do this :
```
csvrAddPath(server, "/", csvrTypePost, callbackFunction, userData);
```
## 3. Starting the server

To start the server, you can call this function by passing the `server` object : 
```
csvrServerStart(server);
```
This function will also initialize two POSIX signal handling : SIGINT and SIGTERM. Therefore, if `csvrServerStart()` returns `csvrSuccess`, you must call `csvrJoin()` function to wait any incoming POSIX signal received by `libcsvr`.  
You can create your own thread(s) before calling the `csvrJoin()` function and join your own thread(s) after calling this function.

## 4. Shutdown the server

To stop the server, you can simply call this function by passing the `server` object : 
```
csvrShutdown(server);
```

For detail, you can see the asynchronous example source.