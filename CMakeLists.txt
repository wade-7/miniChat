cmake_minimum_required(VERSION 3.16)
project(miniChat LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(minichat_server src/server/main.cpp)
add_executable(minichat_client src/client/main.cpp)