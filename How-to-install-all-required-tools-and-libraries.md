This article will help you installing the required tools and libraries to build libnolimits.

# macOS
## Required tools
The easiest way to install the requirements is, to use a package manager like [brew](https://brew.sh/).
If you don´t have ``brew`` installed on your machine, just run this command at a terminal prompt:

```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

You can now easily install the required tools ``cmake`` and ``pkg-config`` by executing 

```
$ brew install cmake
$ brew install pkg-config
```
## Required libraries
Zlib can also installed by using ``brew`` by executing

```
$ brew install zlib
```
Installing GLM library is little different:

```
$ curl -L https://github.com/g-truc/glm/releases/download/0.9.8.3/glm-0.9.8.3.zip -o glm-0.9.8.3.zip
$ unzip glm-0.9.8.3.zip
$ cd glm
$ cmake .
$ make
$ make install
```

# Windows (x64)
## Required tools
You can easily use the ``cmake`` installer:
https://cmake.org/files/v3.8/cmake-3.8.1-win64-x64.msi. Just execute the installer after downloading ``cmake`` for Windows. 
Afterwards ```pkg-config`` can be downloaded here:
