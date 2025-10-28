cmake_minimum_required(VERSION 3.30)
project(cgal-example-project)

set(CMAKE_CXX_STANDARD 14)

find_package(CGAL REQUIRED)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${PROJECT_SOURCE_DIR}/bin")

add_executable(${PROJECT_NAME} main.cpp)

target_link_libraries(${PROJECT_NAME} PUBLIC CGAL::CGAL)