cmake_minimum_required(VERSION 4.5)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_DEBUG_POSTFIX "-d")

project(modules)

option(MODULES_TEST "Test option" OFF)

message(STATUS "MODULES_TEST set to: ${MODULES_TEST}")

add_executable(${PROJECT_NAME})

target_sources(${PROJECT_NAME} PRIVATE FILE_SET CXX_MODULES
  FILES src/hello.cppm
)

target_sources(${PROJECT_NAME} PRIVATE
  src/hello.cpp
  src/main.cpp
)
