# Enabling C/C++ Intellisense in VSCode for the IAR Compiler

It might be interesting to enable C/C++ Intellisense support in Visual Studio Code for the IAR Compiler.

## Pre-requisites
- [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)

## Procedure
In order to get accurate intellisense results, we need 2 header files: the first header is for its internal macros, in `<proj-dir>/.vscode/iccarm_predefined_macros.h` and the second header is for its internal keywords, in `<proj-dir>/.vscode/syntax_icc.h`.

- For generating `<proj-dir>/.vscode/iccarm_predefined_macros.h`, execute the following command in a terminal:
```
/path/to/iccarm --IDE3 --NCG . --predef_macros .vscode/iccarm_predefined_macros.h
```
>:bulb: If the project will use __C++__, then append `-c++` to the previous command.
- Creating `<proj-dir>/.vscode/syntax_icc.h`
Open the file `<ewarm-dir>/config/syntax_icc.cfg`, copy its contents to `<proj-dir>/.vscode/syntax_icc.h` and prepend `#define` for all those entries. The following macros for the `syntax_icc.h` header example was created from the entries taken from the IAR Embedded Workbench for Arm 9.30.1:
```cpp
#define __absolute
#define __arm
#define __big_endian 
#define __cmse_nonsecure_call
#define __cmse_nonsecure_entry
#define __exception
#define __fiq
#define __interwork
#define __intrinsic
#define __irq
#define __little_endian
#define __naked
#define __no_alloc
#define __no_alloc16
#define __no_alloc_str
#define __no_alloc_str16
#define __nested
#define __no_init
#define __noreturn
#define __nounwind
#define __packed
#define __pcrel
#define __ramfunc
#define __root
#define __ro_placement
#define __sbrel
#define __stackless
#define __svc
#define __swi
#define __task
#define __thumb
#define __weak
```
- Enabling VSCode syntax awareness
Enabling VSCode Intellisense awareness for the IAR C/C++ Compiler is performed by creating a file `<proj-dir>/.vscode/c_cpp_properties.json` in the project's folder, containing the following configuration:

```json
{
  "configurations": [
    {
      "name": "IAR",
      "cppStandard": "c++17",
      "configurationProvider": "ms-vscode.cmake-tools",
      "compilerPath": "",
      "forcedInclude": [
        "${workspaceFolder}/.vscode/iccarm_predefined_macros.h",
        "${workspaceFolder}/.vscode/syntax_icc.h"
      ]
    }
  ],
  "version": 4
}
```
### Updating `<proj-dir>/.vscode/settings.json`
Append the following options to the VSCode's working folder settings:
```json
  "cmake.enabledOutputParsers": [
    "cmake",
    "iar"
  ],
  "C_Cpp.errorSquiggles": "Disabled"
```

