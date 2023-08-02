Obtaining the Source Code
-------------------------

To compile Open64 you need to obtain the source code first.

There are two ways:

* Obtain the Source Code as Archive  
You can download the source code from github.com. You can download
different versions from github.com. The master zip file is available
at:

> https://github.com/open64-compiler/open64/archive/master.zip

Extract the source code:

```
unzip master.zip
```

* Obtain the Source Code from our Subversion Repository  
You can also obtain the latest version of our source code from the sub-version repository.
To get the latest version issue the following command:

```
git clone https://github.com/open64-compiler/open64.git open64
```

This will copy the latest code to the directory open64.
You can also surf through the git repository online on github.com.

Prerequisites
-------------

In order to compile Open64 successfully, you should meet the following
requirements:

* Linux based OS   
Currently, Open64 is intensively tested on Linux on IA64/X86_64/IA32. The
recommended OS is Ubuntu 16.04/18.04/20.04/22.04 LTS.

* IA32/x86_64/IA64 based machine  
In this release, Open64 is supported and tested for the Itanium 2 and
IA32/x86_64 architectures. Itanium 1 and generic IA32 are also supported, 
but not tested carefully.

* GNU Make  
You should use an up to date version of Make. The system default versions
on most recent Linux distributions have been tested and work with our
Makefile.

* GCC (GNU Compiler Collection)  
In order to compile the Open64 source code, you need GCC 5.x - 11.x.

* Several standard packages  
```
sudo apt install build-essential bison flex python3 python3-pip openjdk-8-jre openjdk-8-jdk gradle
``` 

* LLVM and Clang
To compile the Clang front-end and RISC-V back-end for Open64, you have two options. You can either install LLVM(11.x to 16.x) and Clang, or you can build them from the source code. The recommended LLVM version is LLVM-14.x 

  - Install the pre-build package
  ```
  sudo apt install llvm-dev libclang-dev
  ```

  - Build LLVM/CLANG from the source code
  Follow the [guide](https://llvm.org/docs/GettingStarted.html#getting-the-source-code-and-building-llvm) here.

Setup the ENV variables
-----------------------

1. Setup the path to LLVM/Clang
Open64 uses `llvm-config` to obtain the path of LLVM libs. Therefore, you need to make sure `llvm-config` is contained in the `$PATH`. `$CLANG_HOME` specifies the path to Clang libs. Usually, `libclang` is located in the same path of LLVM(like `/usr/lib/llvm-14`).  

```bash
# set $CLANG_HOME to be the path to the LLVM library
# for example: export CLANG_HOME="/usr/lib/llvm-15/"
export CLANG_HOME=/PATH/TO/YOUR/LLVM/DIRECTORY

# make sure that "llvm-config" is contained in the $PATH
export PATH=$CLANG_HOME/bin/:$PATH
llvm-config --version
``` 

2. Setup the path to Java8.  
```
export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64/"
```

