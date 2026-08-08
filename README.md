

# sln2cmake

## Description
**sln2cmake** is a Visual Studio extension that automatically converts Visual Studio C++ solutions and project configurations into CMake (`CMakeLists.txt`) files. By parsing VC++ project settings, it extracts include directories, preprocessor definitions, source files, and link dependencies, then generates a compatible CMake build script for each project.

## Features
- Scans all projects in an open Visual Studio solution
- Extracts C++ compiler & linker settings:
  - Include directories (`include_directories`)
  - Preprocessor definitions (`add_definitions`)
  - Source files (`add_executable` / `add_library`)
  - Link directories & dependencies (`link_directories` / `target_link_libraries`)
- Generates a `CMakeLists.txt` file in the root directory of each converted project
- Displays real-time conversion progress in the Visual Studio status bar
- Logs conversion status and messages to the VS Output window

## Installation
1. Download the `.vsix` package from the repository's Releases page.
2. Double-click the `.vsix` file to launch the Visual Studio Installer.
3. Click **Modify** or **Install** following the prompts.
4. Restart Visual Studio when prompted.

Alternatively, install via the Visual Studio Extension Manager:
- Open Visual Studio → **Extensions** → **Manage Extensions**
- Search for `Sln2CMake`
- Click **Download** and follow the installation wizard.

## Usage
1. Open a C++ solution in Visual Studio.
2. Navigate to the **Tools** menu and select the `Sln2CMake` command (or use the assigned keyboard shortcut).
3. The extension will iterate through each project in the solution, showing progress in the status bar.
4. Upon completion, `CMakeLists.txt` files will be created in the root folder of each project.
5. Open the root `CMakeLists.txt` in your code editor and run:
   ```bash
   cmake -B build .
   cmake --build build
   ```

> **Note:** This extension currently only converts Visual C++ projects (`{8BC9CEB8-8B4A-11D0-8D11-00A0C91BC942}`). Other project types (C#, VB, Web, Solution Folders) are skipped during conversion.

## Requirements
- Visual Studio 2017 or later
- Visual Studio C++ development workload installed
- CMake installed on your system (to utilize the generated build files)

## License
This project is provided as-is. Please refer to the repository's LICENSE file for usage rights.
