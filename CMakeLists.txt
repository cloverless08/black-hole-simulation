cmake_minimum_required(VERSION 3.12) # Note: Upgraded from 3.10 for CONFIGURE_DEPENDS

#if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
#    set(CMAKE_BUILD_TYPE Release CACHE STRING "Choose the type of build." FORCE)
#endif()

project(CSC1060_Capstone_Project CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(SDL2 REQUIRED CONFIG)

file(GLOB_RECURSE ALL_SOURCES CONFIGURE_DEPENDS
        "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp"
        "${CMAKE_CURRENT_SOURCE_DIR}/include/*.h"
        "${CMAKE_CURRENT_SOURCE_DIR}/raytrace/*.cpp"
        "${CMAKE_CURRENT_SOURCE_DIR}/raytrace/*.h"
        "${CMAKE_CURRENT_SOURCE_DIR}/main.cpp"
)

add_executable(CSC1060_CAPSTONE_PROJECT ${ALL_SOURCES})

target_compile_definitions(CSC1060_CAPSTONE_PROJECT PRIVATE _USE_MATH_DEFINES SDL_MAIN_HANDLED)


target_compile_options(CSC1060_CAPSTONE_PROJECT PRIVATE
        $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-g -fno-omit-frame-pointer>
)

target_include_directories(CSC1060_CAPSTONE_PROJECT PRIVATE
        "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

target_link_libraries(CSC1060_CAPSTONE_PROJECT PRIVATE
        SDL2::SDL2
)