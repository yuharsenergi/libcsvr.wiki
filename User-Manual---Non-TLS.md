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
## 1.3. Sending Response
## 1.4. Shutdown Server

_Please see the [Synchronous (non TLS) Example](https://github.com/yuharsenergi/libcsvr/tree/master/example/syncronous) section._

# 2. Asynchronous Manual Usage

## 2.1. Server Initialize
## 2.2. Initializing URI Path
## 2.3. Starting Server
## 2.4. URI Callback Function
## 2.5. Shutdown Server

_Please see the [Asynchronous (non TLS) Example](https://github.com/yuharsenergi/libcsvr/tree/master/example/asyncronous) section._