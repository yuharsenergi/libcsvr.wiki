# Welcome to the libcsvr!

Hi ! Thank you for visiting.  
I am currently working in this project by now.  
But feel free to learn, and test this library.  
See [Compilation Guide](https://github.com/yuharsenergi/libcsvr/wiki/Compilation-Guide) and The User Manual page for more information.

## Documentation

The full documentation is on the [libcsvr docsforge](https://libcsvr.docsforge.com/). But somehow, maybe, the server is down or not run again.  
So, please kindly check the wiki page here :
* [User Manual - Non TLS](https://github.com/yuharsenergi/libcsvr/wiki/User-Manual---Non-TLS).
* [User Manual - With TLS](https://github.com/yuharsenergi/libcsvr/wiki/User-Manual---With-TLS).

## Dependencies

* autoconf
* openssl (for TLS)

## Release Note

### [v1.0.0](https://github.com/yuharsenergi/libcsvr/releases/tag/v1.0.0)
Non TLS :
This version can support :
* HTTP version 1.0 and 1.1
* Simple Request type GET, POST.
* The running server can run synchronously or asynchronously. See the example for details.

TLS mode :
* Currently it only support synchronous process. See the example for details.
* The TLS mode still under development.

## In Progress Development

### v1.0.1
* Fixing issue during parsing header for different upper case or lower case character.
* Fixing issue missing adding custom header into header payload during sending the HTTP request.
* Add custom content type in header. Previously it hard-coded into `application/json`
***

**© Ergi, 2022**