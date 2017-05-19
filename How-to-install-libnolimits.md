This article will help you installing ``libnolimits``. Before you start installing ``libnolimits``, you need to [install all requirements](https://github.com/geforcefan/libnolimits/wiki/How-to-install-all-required-tools-and-libraries).

# macOS

On macOS the installation of this library is fairly simple, if you followed the article how to install all required tools and libraries.

You just need to follow this steps:

```
$ git clone https://github.com/geforcefan/libnolimits.git
$ cd libnolimits

$ cmake .
$ make
$ make install
```

Thats it. Now you can link your application with ``libnolimits`` by using the linker flag 
``-lnolimits``.