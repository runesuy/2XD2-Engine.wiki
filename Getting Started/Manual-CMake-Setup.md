# Manual Cmake Setup

This guide will walk you through setting up a basic CMake project for 2XD2 from scratch.

## Getting the 2XD2 on your machine

There are multiple ways to get the 2XD2 library on your machine.
Currently, all available methods are using GitHub.

### Option 1: Using Git Submodules (recommended)
1. Navigate to your project's root directory.
2. Run the following command to add 2XD2 as a submodule:
   ```bash
   git submodule add https://github.com/runesuy/2XD2-Engine.git
   ```
3. Initialize and update the submodule:
   ```bash
    git submodule update --init --recursive
    ```
4. This will clone the 2XD2 repository into a folder named `2XD2-Engine` in your project directory.
5. You can now include 2XD2 in your CMake project.
6. To update the submodule to the latest version, navigate to the `2XD2-Engine` directory and run:
   ```bash
   git pull origin main
   ```
   
### Option 2: using FetchContent 
1. In your `CMakeLists.txt`, add the following code to fetch 2XD2:
   ```cmake
   include(FetchContent)

   FetchContent_Declare(
       2XD2
       GIT_REPOSITORY  git submodule update --init --recursive
   )
    FetchContent_MakeAvailable(2XD2)
   
   target_link_libraries(your_target_name PRIVATE 2XD2_Engine)
    ```
   
2. This will download and include 2XD2 in your project during the CMake configuration step.

### Option 3: Manual Download of a Release
1. Go to the [2XD2 Releases page](https://github.com/runesuy/2XD2-Engine/releases)
2. Download the latest release as a ZIP file.
3. Extract the contents of the ZIP file to a directory of your choice.
4. In your `CMakeLists.txt`, add the path to the extracted 2XD2 directory:
   ```cmake
   add_subdirectory(path/to/extracted/2XD2-Engine 2XD2)
   ```
5. This will include 2XD2 in your project.

   
   

   