### [v1.0.0](https://github.com/yuharsenergi/libcsvr/releases/tag/v1.0.0)
Non TLS :
This version can support :
* HTTP version 1.0 and 1.1
* Simple Request type GET, POST.
* The running server can run synchronously or asynchronously. See the example for details.

TLS mode :
* Currently it only support synchronous process. See the example for details.
* The TLS mode still under development.

### [v1.0.1](https://github.com/yuharsenergi/libcsvr/releases/tag/v1.0.1)
Changes in this release :
- Fixing issue during parsing header for different upper case or lower case character.
- Fixing issue missing adding custom header into header payload during sending the HTTP request.
- Add custom content type in header. Previously it hard-coded into `application/json`.
- Add new parameter in `contentType` in `csvrAddContent` function to set the content-type dynamically. 
- New function `csvrAddContentFromFile` to read content from file.