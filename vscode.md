## Visual Studio Code
If you want to use Visual Studio Code editor, CppMagic helps to create some Json files for VSCode based on project configurations.

>Just execute:
```
cppmagic.py prepare -e vscode
```
>The script will create the **c_cpp_properties.json**, **launch.json** and **tasks.json** files.

>The above command will be put in **tasks.json**, so every time you change the project configuration just execute the task *'CppMagic - Prepare Visual Studio Code'* to update the Json files.

``` json
    {
      "type": "shell",
      "command": "cppmagic.py",
      "label": "CppMagic - Prepare Visual Studio Code",
      "presentation": {
        "echo": true,
        "reveal": "always",
        "focus": true,
        "panel": "shared"
      },
      "problemMatcher": [],
      "args": [
        "prepare",
        "-e",
        "vscode"
      ]
    },
```