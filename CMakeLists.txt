cmake_minimum_required(VERSION 3.10)

project(CMakeTemplate C)

include(FetchContent)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

if(TEST)

    include(CTest)
    add_subdirectory(tests)

else()

    add_subdirectory(src)

endif()