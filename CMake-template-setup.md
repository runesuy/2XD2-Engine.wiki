# Using the CMake Template Project

This guide will walk you through setting up a new 2XD2 project using the official CMake template project. This method is recommended for users who prefer using CMake as their build system.

## Prerequisites
Before you begin, ensure you have the following installed on your system:
- CMake (version 3.15 or higher)
- A C++ compiler (GCC, Clang, or MSVC)
- Git

## Steps to Set Up Your Project

1. Create your own GitHub repository out of the [template](https://github.com/runesuy/2XD2-Template-Project).
   More information about using GitHub templates can be found [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template).

2. Customize the project:
   - Clone your new repository to your local machine.
   - Open the `CMakeLists.txt` file and modify the project name, version, and other settings as needed.
   - Add your source files to the `src` directory.
   By default, all files in the `src` folder are included in the build.