# 1. Synchronous Manual Usage

## 1.1. Server Initialize
```
csvrServer_t *server = NULL;
server = csvrInit(PORT);
```
To initialize the server, we must call the `csvrInit()` function first by passing the port number which we want to use. Then, during a successful operation inside `csvrInit()`, it will return an allocated `csvrServer_t*` object structure pointer which will be used for csvr runtime process.

### 1.1.1. Runtime process
After the initialization process success, the server is ready to receive any incoming data from the opened socket by calling `csvrRead()`. But, in order to keep the server running, the must create a while loop process to keep repeat the socket reading process open. Or, if you have any other process, just simply create the `csvrRead()` own threads process, and join with your other process in different threads.
 
## 1.2. Receiving Data
To get any incoming request, we can call the `csvrRead()` functions by passing the `server` object which has been initialized using `csvrInit()` before and the `(csvrRequest_t *)request` structure pointer as the 2nd arguments :
```
csvrRead(server, request);
```
See the `csvrRequest_t` data structure page for details.
## 1.3. Sending Response
After receiving the request, the user can send the response by doing this : 
```
/* Set the response payload */
csvrAddContent(response, "{\"status\":\"OK\"}");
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

_Please see the [Synchronous (non TLS) Example](https://github.com/yuharsenergi/libcsvr/tree/master/example/syncronous) section._

***

# 2. Asynchronous Manual Usage

## 2.1. Server Initialize
```
csvrServer_t *server = NULL;
server = csvrInit(PORT);
```
To initialize the server, we must call the `csvrInit()` function first by passing the port number which we want to use. Then, during a successful operation inside `csvrInit()`, it will return an allocated `csvrServer_t*` object structure pointer which will be used for csvr runtime process.
## 2.2. Initializing URI Path
The user can set its own URL path by calling `csvrAddPath()` function. It needs 5 arguments as explained below : 
* 1st argument is the `server` pointer that has been initialized with `csvrInit()`.
* 2nd argument is the user desired path as string type `(char*)` argument.
* 3rd argument is the URI path type (e.g. POST, GET, DELETE, etc) as defined using `csvrRequestType_e` enumeration.
* 4th argument is the user callback function. The libcsvr will attempt to call this function to processed the user business logic during the runtime process. If it sets to NULL, then libcsvr will response the request with `404 Not Found`.
* 5th argument is the pointer to the user data. It can be anything as a `(void*)` type pointer.

For example, below is two times calling `csvrAddPath()` function for defining path "/" with POST and GET type : 
```
/* Set path '/' with POST type */
userStructure_t *example;
example = calloc(1,sizeof(userStructure_t));
csvrAddPath(server, "/", csvrTypePost, callbackFunction, (void*)&example);

/* Set path '/' with GET type */
userConfig_t *config;
config = calloc(1,sizeof(userConfig_t));
csvrAddPath(server, "/", csvrTypeGet, callbackFunction, (void*)config);
```

## 2.3. Starting Server

## 2.4. URI Callback Function
## 2.5. Shutdown Server
The server can be stopped by calling this function by passing `server` which has been initialized with `csvrInit()` :
```
csvrShutdown(server);
```
This function will close the server main socket descriptor, and release all allocated memory that has been used by libcsvr runtime process.  

_Please see the [Asynchronous (non TLS) Example](https://github.com/yuharsenergi/libcsvr/tree/master/example/asyncronous) section._