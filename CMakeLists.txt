# Sets the minimum CMake version required
cmake_minimum_required(VERSION 3.28)

# Defines the project name and metadata
project(main)

# Specifies the C++ standard (e.g., 11, 14, 17, 20)
set(CMAKE_CXX_STANDARD 17)

# Creates an executable target from source files
add_executable(main
        main.cpp
)
