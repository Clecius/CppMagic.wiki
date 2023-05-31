## Simple [raylib](https://www.raylib.com/) GCC Project on Linux

### This tutorial teaches how to set a simple [raylib](https://www.raylib.com/) project using [Visual Studio Code](https://code.visualstudio.com/). Actually I'm using [VSCodium](https://vscodium.com/), which is an alternative compilation of VS Code and works in the same way.

<br>

---

<br>

> ## Remember, to complete this tutorial you will need:
1. A [Linux](https://www.linux.org/) operating system with [build-essentials](https://linuxhint.com/install-build-essential-ubuntu/) packages installed;
2. [Python 3](https://www.python.org/) installed with [Colorama](https://pypi.org/project/colorama/);
3. The [CppMagic.py](https://github.com/Clecius/CppMagic) script on a directory in the system path (or just put the script directly in the project directory).
4. All required [libraries](https://github.com/raysan5/raylib/wiki/Working-on-GNU-Linux) for [raylib](https://www.raylib.com/) to work.

<br>

---

<br>

> ## Building the environment.

<br>

1. My version of VSCodium;
2. The directory of project;
3. Directory source for raylib files;
4. raylib include directory;
5. raylib static library for Linux.

![raygcclinux01](https://github.com/Clecius/CppMagic/assets/7787140/61f62b47-d615-4d39-baa0-1117679a7c93)

<br>

---

<br>

> Let's use the **CppMagic** script to create a simple C/C++ project structure.

![raygcclinux02](https://github.com/Clecius/CppMagic/assets/7787140/b71cf62a-a689-4ff1-9d00-5bd06334d23d)

<br>

---

<br>

> Open the project folder in VS Code editor.

![raygcclinux03](https://github.com/Clecius/CppMagic/assets/7787140/76ee92ff-ffa7-4428-ac12-e37a2bef5f7a)

<br>

---

<br>

> During the execution of **CppMagic** script the configuration files for VS Code were created based on project structure and configuration.

![raygcclinux04](https://github.com/Clecius/CppMagic/assets/7787140/bfd581fb-8f2b-41c8-aa79-c03026ab9d5e)

<br>

---

<br>

> All tasks and launch options needed for the project were defined.

![raygcclinux05](https://github.com/Clecius/CppMagic/assets/7787140/1ec58d27-4e75-4881-a62e-901a066a88e7)
![raygcclinux06](https://github.com/Clecius/CppMagic/assets/7787140/c67608c2-d483-427c-bc73-83158747431d)

<br>

---

<br>

> Executing **'Build gcc x64 build'** task will produce a binary console that just prints 'Hello CppMagic!'.

![raygcclinux07](https://github.com/Clecius/CppMagic/assets/7787140/c3b78263-7a4c-4c90-883e-7ad732a6657f)

<br>

---

<br>

## Now, let's adapt the project to compile a raylib example.

<br>


1. Copy the **'include'** directory from raylib files into 'include' directory in project structure and rename it to **raylib**;
2. Add a new 'include' option in Json file **project.json** (line 18);
3. Copy the raylib example source code file **core_2d_camera.c** into 'source' directory in project structure;
4. Add a new 'source' C option in Json file **project.json** (line 23);
5. Remove the example C source file option created by CppMagic (line 22);
6. Remove the example C++ source file option created by CppMagic (line 26);
7. Copy the static library file **'libraylib.a'** from raylib into **'library/gcc-linux/x64'** directory in project structure (configuration follow).

![raygcclinux08](https://github.com/Clecius/CppMagic/assets/7787140/c92cc7a1-6e2f-46de-8ef0-a64aaeb6e1d1)

<br>

> Before we proceed to library configuration, let's check the raylib example code.

See that there's an error shown by VS Code C/C++ intellisense extension.

![raygcclinux09](https://github.com/Clecius/CppMagic/assets/7787140/d9ee3e86-6b27-4ec4-9032-d7e219429c66)

We need to update the VS Code C/C++ configuration file with the new options we changed early.

To do so, call the VS Code task **'CppMagic - Prepare Visual Studio Code'**.

![raygcclinux10](https://github.com/Clecius/CppMagic/assets/7787140/e6147f3e-3135-4bc9-b48a-b268082aaba6)

This will fix the issue.

![raygcclinux11](https://github.com/Clecius/CppMagic/assets/7787140/c2968cb7-1ccc-4cdf-9a76-d85fd906dcf6)

<br>

---

<br>

> Go on and add the library options on 'lib' in 'gcc-linux.json' file.

![raygcclinux12](https://github.com/Clecius/CppMagic/assets/7787140/74af0f51-c640-4103-a130-73729475f47b)

The path to library is already configured on the end part of 'project.json' file.

``` json
  "lib_dir": [
    "${ProjectDir}library/${Mode}-${System}/${Platform}/${Configuration}",
    "${ProjectDir}library/${Mode}-${System}/${Platform}"
  ]
```
The **'dl'** library is needed to permit the project to link with dynamic system libraries.

<br>

---

<br>

> To finish, execute the **'Build gcc x64 debug'** task on VS Code.

![raygcclinux13](https://github.com/Clecius/CppMagic/assets/7787140/528df5ba-551c-4fea-a055-4a042913db10)

![raygcclinux14](https://github.com/Clecius/CppMagic/assets/7787140/5e43f98e-7610-4ccf-b57e-71355ef2bb51)

## Another option to compile and run is to press **F5** to execute **'Run gcc (linux) x64 debug'** launch option configured by CppMagic on VS Code.

<br>

[Video Tutorial](https://youtu.be/9cB4XEO_fMc)

# Have a happy coding!