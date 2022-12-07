## 1. Ways to Build
In order to build this library, there are several ways to compile this library :
### 1.1. Copying Source
You can copy all the `*.c` file inside the [src](https://github.com/yuharsenergi/libcsvr/tree/master/src) directory and include the `*.h` file inside the [include](https://github.com/yuharsenergi/libcsvr/tree/master/include) directory in your project files.  
Don't forget to include these LDFLAGS and CPPFLAGS in your compilation command : 
```
-lpthread -D_GNU_SOURCE
```
### 1.2. Autoconf
In this project, I have provided the autoconf compilation tools to create the shared library and static library.  
To use the autoconf compilation tools, you must install the autoconf first by following its official [autoconf website](https://www.gnu.org/software/autoconf/).  
By default, you would probably take these steps for linux distribution which outputs will be installed inside the `/usr/lib` directory :
```
$ autoreconf -fvi
$ ./configure
$ make
$ make install
```

But I suggest to create your own `/path/to/your/libcsvr/output/directory` to use this library, and linking your application using the created shared / static shared file. For example :
```
$ autoreconf -fvi
$ ./configure --prefix=/path/to/your/libcsvr/output/directory
$ make
$ make install
```

## 2. Dependencies
* [autoconf](https://www.gnu.org/software/autoconf/)