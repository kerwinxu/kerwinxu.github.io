---
layout: post
title: "vscode中用msys2编译"
date: "2026-10-08"
categories: ["计算机语言", "c"]
math: true
---

这里只是编译一个文件的情况。
在.vscode文件夹中新建"tasks.json"文件

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build active C++ file",
      "type": "shell",
      "command": "gcc.exe",
      "args": [
        "-g",
        "-Wall",
        "-Wextra",
        "'${file}'",
        "-o",
        "'${workspaceFolder}\\build\\${fileBasenameNoExtension}.exe'"
      ],
      "options": {
        "cwd": "${workspaceFolder}",
        "env": {
          "PATH": "D:\\Ruby34-x64\\msys64\\ucrt64\\bin;D:\\Ruby34-x64\\msys64\\usr\\bin;${env:PATH}",
          "MSYSTEM": "UCRT64",
          "CHERE_INVOKING": "1"
        },

      },
      "problemMatcher": ["$gcc"],
      "group": {
        "kind": "build",
        "isDefault": true
      }
    }
  ]
}


```

而"launch.json"文件如下：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "F5: Build and debug active C++ file",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/${fileBasenameNoExtension}.exe",
      "args": [],
      "stopAtEntry": false,
      "cwd": "${workspaceFolder}",
      "environment": [
        {
          "name": "PATH",
          "value": "D:\\Ruby34-x64\\msys64\\ucrt64\\bin;D:\\Ruby34-x64\\msys64\\usr\\bin;${env:PATH}"
        }
      ],
      "externalConsole": false,
      "MIMode": "gdb",
      "miDebuggerPath": "gdb.exe",
      "preLaunchTask": "build active C++ file",
      "setupCommands": [
        {
          "description": "Enable pretty-printing for gdb",
          "text": "-enable-pretty-printing",
          "ignoreFailures": true
        }
      ]
    }
  ]
}


```

按f5就可以自动编译运行了。
