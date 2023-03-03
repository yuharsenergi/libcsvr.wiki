# Welcome to the libcsvr!

Hi ! Thank you for visiting.  
I am currently working in this project by now.  
But feel free to learn, and test this library.  
See [Compilation Guide](https://github.com/yuharsenergi/libcsvr/wiki/Compilation-Guide) and The User Manual page for more information.

## Latest Release

### [release-1.0.1](https://github.com/yuharsenergi/libcsvr/releases/tag/v1.0.1)

## Documentation

The full documentation is on the [libcsvr docsforge](https://libcsvr.docsforge.com/). But somehow, maybe, the server is down or not run again.  
So, please kindly check the wiki page here :
* [User Manual - Non TLS](https://github.com/yuharsenergi/libcsvr/wiki/User-Manual---Non-TLS).
* [User Manual - With TLS](https://github.com/yuharsenergi/libcsvr/wiki/User-Manual---With-TLS).

## Dependencies

* autoconf
* openssl (for TLS)

## Release Note

Please see the [Release Note](https://github.com/yuharsenergi/libcsvr/wiki/Release-Notes) page.

***

## In Progress Development

### v1.0.2
* Got an issue when processing more than 100 request at the same time with network delay/hiccup, then some of the request will be invalid.
* Got issue during socket caching for asynchronous mode. Problem already found due to wrong free pointer location.
***
**© Ergi, 2022**