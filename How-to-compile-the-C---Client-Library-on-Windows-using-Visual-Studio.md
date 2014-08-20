# Introduction

This text addresses developers who would like to use XtreemFS directly in their C++ (Windows) applications.

**Note:** Please do **not mix up** the **client library libxtreemfs** with the **XtreemFS client for Windows** (internally also known as **CbFSAdapter**). The CbFSAdapter can be used to mount an XtreemFS volume as network drive on Windows. It uses the client library libxtreemfs. However, you can only compile the client library itself and not the CbFSAdapter. The reason for that is that we use the Callback Filesystem (CbFS) to realize this functionality. It is a closed-source commercial software by [EldoS Corporation](http://www.eldos.com/cbfs/) who granted us a free developer license because we’re an open-source project. Unfortunately, we must not pass this license on and therefore only we are able to compile the CbFSAdapter. 

# Overview

Compiling the C++ libxtreemfs on a Windows system can be rather tricky as our code requires the installation of thirdparty tools and libraries:

 * CMake for generating the Visual Studio project files

 * Google Protocol Buffers library which we use for our RPC protocol

 * Boost C++ which eases the development of C++ code

 * OpenSSL to provide secure data transmission

This text describes how to retrieve, install and build these requirements. It assumes an existing Visual Studio 2010 installation on a Windows 7 64 Bit system (32 Bit users just have to do minor changes). Afterwards, you will be able to build the "example_libxtreemfs" project which shows you how to use the C++ libxtreemfs.

# Thirdparty Tools and Libraries

## Get XtreemFS sources

Get a local copy of the XtreemFS source code from https://github.com/xtreemfs/xtreemfs

The remaining document assumes it is located in `C:\XtreemFS\git-xtreemfs`.

## Install CMake

Get the CMake "Windows (Win32 Installer)" from [http://www.cmake.org/cmake/resources/software.htm](http://www.cmake.org/cmake/resources/software.htm) and install it. To ease things, let CMake add itself to your system's PATH variable.

## Install OpenSSL libraries

Download the required "Visual C++ 2008 Redistributables" for your system and the OpenSSL Windows binaries from [http://www.slproweb.com/products/Win32OpenSSL.html](http://www.slproweb.com/products/Win32OpenSSL.html). I did choose "Win32 OpenSSL v1.0.0k" and installed it to the default path `C:\OpenSSL-Win32`. When asked, select to install shared DLL into Windows path instead of OpenSSL installation directory. If you choose a non default path, you have to specify the option `-DOPENSSL_ROOT_DIR="path to OpenSSL installation"`` when executing `cmake`.

## Build Google Protobuf library

We include a copy of the Google Protobuf source code in our code repository. Open the file `C:\XtreemFS\git-xtreemfs\cpp\thirdparty\protobuf-2.5.0\vsprojects\protobuf.sln` in Visual Studio. If asked, let Visual Studio update the project files to the latest version. Now build the solution for the configurations "Debug" and “Release”. Later, libxtreemfs will be linked against the created file `libprotobuf.lib`.

## Download Boost headers and precompiled libraries

The XtreemFS code requires the Boost headers and certain Boost libraries. Instead of compiling them on your own, you can get the compiled Windows libraries from: [http://sourceforge.net/projects/boost/files/boost-binaries/](http://sourceforge.net/projects/boost/files/boost-binaries/). The installer also includes the header files.

I downloaded the file "boost_1_55_0-msvc-10.0-32.exe". Select `C:\XtreemFS` as install directory i.e., for Boost 1.55 the installer should use the path `C:\XtreemFS\boost_1_55_0`.

"cmake" does not find the libraries if they are not in the sub-directory "lib". However, the installer created a more specific "lib-..." directory e.g., "lib32-msvc-10.0". Rename it to "lib".

## Run CMake to generate the Visual Studio project files

Almost there :-)

* Run "cmd" to open a Windows console and change to the location of the XtreemFS C++ source directory.

  `cd \XtreemFS\git-xtreemfs\cpp`

* Create the directory "build" which will contain all build files and change to it.
  
  ```
  mkdir build
  cd build
  ```

* Now run CMake to generate the project files. Tell it to use the CMakeLists.txt file from the parent directory ("..") and to use it the generator for Visual Studio 2010 32 Bit (-G "Visual Studio 10"). Additionally, you have to specify the location of the Boost root directory:

  `cmake .. -G "Visual Studio 10" -DBOOST_ROOT="C:\XtreemFS\boost_1_55_0"`

By default libxtreemfs is compiled as 32 Bit version. However, you can also use the generator "Visual Studio 10 Win64" for 64 bit files instead. 

![Screenshot showing the cmdline used to compile XtreemFS for Windows](screenshot-win_compile.png)

# Compile example_libxtreemfs

Once the Visual Studio project files were successfully created by CMake, open the file `cpp.sln` from the `build` directory in Visual Studio. Now you can build this solution and execute `example_libxtreemfs.exe` to get a small demonstration of the available libxtreemfs functions. Study the file `example_libxtreemfs.cpp` to learn to use libxtreemfs. Have a look at the files `libxtreemfs/volume.h` and `libxtreemfs/file_handle.h` which contain all available functions with a detailed documentation.

From here on, you can start using the "example_libxtreemfs" as a base for your own C++ application.

If you have any questions or comments, please send a message to our mailing list: http://groups.google.com/group/xtreemfs