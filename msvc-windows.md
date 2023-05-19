## Simple MSVC Project on Windows
You will need a Windows system with Python 3 (and Colorama) and MSVC Compiler/Linker command line, but intalling entire Visual Studio solution works the same way.

>This command will create a very simple project structure.
```
cppmagic.py prepare -m gcc -e simple
```
```
.
├── cppmagic
│   ├── msvc.json      <- MSVC options for Windows
│   └── project.json   <- Project configuration
├── include
├── library
│   └── msvc-windows
│       └── x64
│           └── debug
└── source
    └── main.cpp       <- Sample source file
```
>Now lets compile it with debugging information.
```
cppmagic.py build -m msvc -p x64 -c debug
```
**DO NOT FORGET TO SET THE SPECIAL VARIABLES (in msvc.json) TO INFORM THE MSVC COMPILER WICH INSTALLED LIBRARY VERSION TO USE.**

E.g.
``` json
  "var": {
    "winsdk_version": "10.0.19041.0",
    "vc_version": "14.33"
  },
```
```
.
├── build
│   ├── msvc-windows
│   │   └── x64
│   │       └── debug
│   │           ├── Example.exe         <- Generated final binary file
│   │           ├── Example.ilk
│   │           ├── Example.pdb
│   │           └── intermediate
│   │               └── Example
│   │                   ├── main.obj    <- Object file from source code
│   │                   └── vc140.pdb
│   └── run
├── cppmagic
│   ├── msvc.json
│   └── project.json
├── include
├── library
│   └── msvc-windows
│       └── x64
│           └── debug
├── source
│   └── main.cpp
└── temp
    └── msvc
        ├── config.json       <- Big Json file (mix from project.json and msvc.json)
        ├── msvc-header.json  <- ( CppMagic build control file )
        └── msvc-lnk.par      <- Linker command line
```