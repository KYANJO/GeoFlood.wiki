Whenever code changes are made, it can often lead to the introduction of new bugs. Debugging can become particularly complex when dealing with languages like C, C++, Fortran, and CUDA, as used in GeoFlood, especially when the code involves parallelization. Debugging tools such as `gdb`, `cuda-gdb`, and `ddd` become necessary, requiring the code to be compiled with debugging flags `-g` for CPU code and `-G` for CUDA-accelerated code. Using these debuggers, especially in terminal environments to navigate through code executing across multiple blocks or thousands of threads, presents a significant challenge. For guidance on utilizing cuda-gdb, for instance, you can refer to the documentation at [cuda-gdb](https://www.cs.cmu.edu/afs/cs/academic/class/15668-s11/www/cuda-doc/cuda-gdb.pdf).

Visual Studio Code (VSCode), however, simplifies the debugging process considerably. It enhances visibility into the debugging process through its integrated debugger. Setting breakpoints is as straightforward as clicking on the line numbers within the editor where you want the execution to halt for inspection. To effectively use this feature, configuring a `launch.json` file correctly is crucial. Below is an example of a `launch.json` file tailored for debugging the Malpasset dam break problem, which can be easily adapted for similar tasks. Depending on the specific requirements of your project, the necessity of a `tasks.json` file varies.

## launch.json file
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug CUDA Application",
      "type": "cppdbg",
      "request": "launch",
      "program": "/home/brian/geoflood_project/GeoFlood/examples/cpu_cuda/malpasset/malpasset_cpucuda",
      "args": ["-F", "geoflood.ini", "--user:cuda=1"], // Add any command line arguments 
      "stopAtEntry": false,
      "cwd": "/home/brian/geoflood_project/GeoFlood/examples/cpu_cuda/malpasset",
      "environment": [],
      "externalConsole": false,
      "MIMode": "gdb",
      "miDebuggerPath": "/usr/bin/cuda-gdb", // Adjusted to your cuda-gdb installation path
      "setupCommands": [
        {
          "description": "Enable pretty-printing for gdb",
          "text": "-enable-pretty-printing",
          "ignoreFailures": true
        }
      ],
      "preLaunchTask": "build",  // Ensure this matches a build task label defined in tasks.json
      "logging": {
        "engineLogging": false,
        "trace": false,
        "traceResponse": false
      }
    }
  ]
}
```

This approach greatly facilitates navigating through and inspecting code, streamlining the debugging process.