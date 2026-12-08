cmake_minimum_required(VERSION 3.21)
include(${CMAKE_CURRENT_LIST_DIR}/qpm_defines.cmake)

project(${COMPILE_ID})
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

file(GLOB_RECURSE SOURCE_FILES src/*.cpp)
add_library(${COMPILE_ID} SHARED ${SOURCE_FILES})

target_include_directories(${COMPILE_ID} PRIVATE include shared extern/includes)
target_link_libraries(${COMPILE_ID} PRIVATE -llog)

include(${EXTERN_DIR}/includes/bsml/shared/bsml.cmake OPTIONAL)
