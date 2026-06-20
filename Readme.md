# CMake Template with VSCode
This repository contains a simple C application that prints "Hello World" to the console.

It uses VSCode as IDE, CMake for build management and Unity for unit testing.

## Prerequisites
Install your development environment with the following steps:
1. [Download CMake](https://cmake.org/download/)
2. [Download Visual Studio Code](https://code.visualstudio.com/download?_exp_download=fb315fc982)
3. Install following extensions on VSCode:
    - C/C++
    - C/C++ DevTools
    - C/C++ Extension Pack
    - C/C++ Themes
    - CMake Tools
4. For installing C/C++ toolchain, refer you to specific link:
    - For Linux: [Using C++ on Linux in VS Code](https://code.visualstudio.com/docs/cpp/config-linux)
    - For Windows: [Using GCC with MinGW](https://code.visualstudio.com/docs/cpp/config-mingw)

## Configuration and compilation of the Project
### On Command-Line Interface (CLI)
Before to configure your workspace, list existing preset on the project:
```sh
cmake --list-presets
```

On this project, you have 2 choices:
- **Build debug executable**: *debug* mode
- **Build test suite**: *test* mode

> [!NOTE]
> Refer you to *CMakePresets.json* file for having preset configuration settings.

#### Debug mode
1. Configure the project with *debug* preset:
```sh
cmake --preset debug
```
2. Build the project:
```sh
cmake --build build/debug
```
3. Run the application:
```sh
./build/debug/src/cmake_template
```

#### Test mode
1. Configure the project with *test* preset:
```sh
cmake --preset test
```
2. Build the project:
```sh
cmake --build build/test
```
3. Launch test suite:
```sh
ctest -V --test-dir build/test
```

> [!TIP]
> *-V,--verbose* CTest argument is to enable verbose output from tests.

### On VS Code (IDE)
Execute the following steps to configure, build and run the executable:
1. On the **Activity Bar**, click on **CMake** Tools view
2. Click on **Project Status** to have a drop-down menu
3. On the **Configure** node, click on **Select Configure Preset**
4. Select the expected preset: *Build debug executable* or *Build test suite*
4. On the **Configure** node, click on **Configure**
5. On the **Build** node, click on **Build**
6. On step 4, if you had chosen:
    - *Build debug executable*: on the **Launch** node, click on **Run in Terminal**
    - *Build test suite*: on the **Test** node, click on **Run Tests**

For deeper informations, refer you to https://code.visualstudio.com/docs/cpp/cmake-linux.

## Debugging of the Project
Prior to debug your application, make sure you are building on **debug** mode and after execute the following steps:
1. Click on **Run and Debug** on the **Activity Bar**
2. Select **gdb** configuration
3. Click on **Start Debugging**

> [!NOTE]
> **gdb** configuration is defined on the *.vscode/launch.json* file.

## CI/CD
A Github Action workflow is available on *.github/workflows/basic.yml*.