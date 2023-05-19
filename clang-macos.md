## Simple Clang Project on macOS
You will need a macOS system with Python 3 (and Colorama) and essential building tools installed, no need for Make Utilities nor Autotools.

>This command will create a very simple project structure.
```
cppmagic.py prepare -m clang -e simple
```

```
.
├── cppmagic
│   ├── clang-darwin.json  <- Clang options for macOS
│   └── project.json       <- Project configuration
├── include
├── library
│   └── clang-darwin
│       └── x64
│           └── debug
└── source
    └── main.cpp           <- Sample source file
```
>Now lets compile it with debugging information.
```
cppmagic.py build -m clang -p x64 -c debug
```
```
.
├── build
│   ├── clang-darwin
│   │   └── x64
│   │       └── debug
│   │           ├── Example         <- Generated final binary file
│   │           └── intermediate
│   │               └── Example
│   │                   └── main.o  <- Object file from source code
│   └── run
├── cppmagic
│   ├── clang-darwin.json
│   └── project.json
├── include
├── library
│   └── clang-darwin
│       └── x64
│           └── debug
├── source
│   └── main.cpp
└── temp
    └── clang
        ├── clang-header.json  <- ( CppMagic build control file )
        ├── clang-lnk.par      <- Link command line
        ├── clang-lpp.par      <- Compile command line
        └── config.json        <- Big Json file (mix from project.json and clang-darwin.json)
```