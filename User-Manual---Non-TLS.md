# 1. Synchronous Manual Usage
Simple usage example (main) :
```
/* Preparing resource */
csvrResponse_t *response = NULL;
csvrRequest_t *request = NULL;
response = calloc(1, sizeof(csvrResponse_t));
request  = calloc(1, sizeof(csvrRequest_t));

/* section 1.1 */
csvrServer_t *server = NULL;
server = csvrInit(PORT);

/* section 1.2 */
csvrRead(server, request);

/* section 1.3 */
csvrAddContent(response, applicationJson, "{\"status\":\"OK\"}");
csvrSendResponse(request, response);
csvrReadFinish(request, response);

/* section 1.4 */
csvrShutdown(server);

/* Releasing resource */
free(request);
free(response);
```

## 1.1. Server Initialize
```
csvrServer_t *server = NULL;
server = csvrInit(PORT);
```
To initialize the server, the user must call the `csvrInit()` function first by passing the port number which the user want to use. Then, during a successful operation inside `csvrInit()`, it will return an allocated `csvrServer_t*` object structure pointer which will be used for csvr runtime process.

### 1.1.1. Runtime process
After the initialization process success, the server is ready to receive any incoming data from the opened socket by calling `csvrRead()`. But, in order to keep the server running, the user must create a while loop process to keep repeat the socket reading process open. Or, if you have any other process, just simply create the `csvrRead()` own threads process, and join with your other process in different threads. See the example directory for details.
 
## 1.2. Receiving Data
To get any incoming request, the user can call the `csvrRead()` functions by passing the `server` object which has been initialized using `csvrInit()` before and the `(csvrRequest_t *)request` structure pointer as the 2nd arguments :
```
csvrRead(server, request);
```
See the `csvrRequest_t` data structure page for details.

## 1.3. Sending Response
After receiving the request, the user can send the response by doing this, (example) : 
```
/* Set the response payload */
csvrAddContent(response, applicationJson, "{\"status\":\"OK\"}");
/* Tell the libcsvr to send the response */
csvrSendResponse(request, response);
/* Tell the libcsvr to finish the session */
csvrReadFinish(request, response);

```
## 1.4. Shutdown Server
The server can be stopped by calling this function by passing `server` which has been initialized with `csvrInit()` :
```
csvrShutdown(server);
```
This function will close the server main socket descriptor, and release all allocated memory that has been used by libcsvr runtime process.

_Please see the [Synchronous (non TLS) Example](https://github.com/yuharsenergi/libcsvr/tree/master/example/syncronous) section for details._

***

# 2. Asynchronous Manual Usage
Simple usage example (main) :
```
/* section 2.1 */
csvrServer_t *server = NULL;
server = csvrInit(PORT);

/* section 2.2 */
userConfig_t *userConfig = NULL;
userConfig = calloc(1,sizeof(userConfig_t));

csvrAddPath(server, "/", csvrTypePost, callbackFunction, userConfig);
csvrAddPath(server, "/", csvrTypeGet, callbackFunction, userConfig);

/* section 2.3 */
csvrServerStart(server);

/* section 2.3.1 */
csvrJoin(server);

/* section 2.5 */
csvrShutdown(server);

/* releasing resource */
free(userConfig);
```

Simple callback function example :
```
/* section 2.4 */
void *callbackFunction(csvrRequest_t *request, void *userData)
{
    /* user can use their configuration by casting like this , example */
    userConfig_t *config = (userConfig_t*)userData;
    
    /* preparing resource */
    csvrResponse_t *response = NULL;
    response = calloc(1, sizeof(csvrResponse_t));
    
    /* section 2.4.1 */
    csvrAddContent(response, applicationJson, "{\"id\":%d,\"request\":%s}", session,request->content ? request->content : "\"\"");
    csvrSendResponse(request, &response);
    csvrReadFinish(request, response);
    
    /* releasing resource */
    free(response);

    /* the returned value of the callback function is being ignored by libcsvr */
    return NULL;
}
```

## 2.1. Server Initialize
```
csvrServer_t *server = NULL;
server = csvrInit(PORT);
```
To initialize the server, the user must call the `csvrInit()` function first by passing the port number which the user want to use. Then, during a successful operation inside `csvrInit()`, it will return an allocated `csvrServer_t*` object structure pointer which will be used for csvr runtime process.

## 2.2. Initializing URI Path
The user can set its own URL path by calling `csvrAddPath()` function. It needs 5 arguments as explained below : 
* 1st argument is the `server` pointer that has been initialized with `csvrInit()`.
* 2nd argument is the user desired path as string type `(char*)` argument.
* 3rd argument is the URI path type (e.g. POST, GET, DELETE, etc) as defined using `csvrRequestType_e` enumeration.
* 4th argument is the user callback function. The libcsvr will attempt to call this function to processed the user business logic during the runtime process. If it sets to NULL, then libcsvr will response the request with `404 Not Found`.
* 5th argument is the pointer to the user data. It can be anything as a `(void*)` type pointer.

For example, below is two times calling `csvrAddPath()` function for defining path "/" with POST and GET type : 
```
/* For example if the user want to pass our configuration to the callback function */
userConfig_t *userConfig = NULL;
userConfig = calloc(1,sizeof(userConfig_t));

/* Set path '/' with POST type */
csvrAddPath(server, "/", csvrTypePost, callbackFunction, userConfig);

/* Set path '/' with GET type */
csvrAddPath(server, "/", csvrTypeGet, callbackFunction, userConfig);
```

## 2.3. Starting Server
To start the server asynchronous mode, simply calling this function by passing the `(csvrServert_t*)server` object structure : 
```
csvrServerStart(server);
```
### 2.3.1. Threads blocking
This function will spawn a new threads and initialize any POSIX signal handler SIGINT and SIGTERM. So, in order to libcsvr keep running, the user must call the `csvrJoin(server);` if the `csvrServerStart()` returns `csvrSuccess`. If the user has its other different business logic, then the user can spawn another threads before calling `csvrJoin()` function.

## 2.4. URI Callback Function
This callback function will be used by libcsvr to do the user business logic after the desired request in the defined path with the pair callback function is received by libcsvr.
### 2.4.1. Sending response
The user then can send the request response by doing the same step in section [1.3. Sending Response](##13-sending-response) above

## 2.5. Shutdown Server
The server can be stopped by calling this function by passing `server` which has been initialized with `csvrInit()` :
```
csvrShutdown(server);
```
This function will close the server main socket descriptor, and release all allocated memory that has been used by libcsvr runtime process.  

_Please see the [Asynchronous (non TLS) Example](https://github.com/yuharsenergi/libcsvr/tree/master/example/asyncronous) section for details._