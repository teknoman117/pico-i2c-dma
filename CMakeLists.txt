cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)

include(pico_sdk_import.cmake)
include(FreeRTOS_Kernel_import.cmake)

project(pico_i2c_dma C CXX ASM)

option(BUILD_EXAMPLES "Build examples demonstrating usage of pico-i2c-dma" ON)

pico_sdk_init()

# Only build examples if they're enabled
if(BUILD_EXAMPLES)
    add_subdirectory("examples")
endif()

add_subdirectory("src")

