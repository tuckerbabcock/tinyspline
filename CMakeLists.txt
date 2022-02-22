cmake_minimum_required(VERSION 3.12)
project(tinyspline)

# Turn on folders
set_property(GLOBAL PROPERTY USE_FOLDERS ON)

# check if tinyspline is built as a subproject or if it is the main project
set(MAIN_PROJECT OFF)
if (CMAKE_CURRENT_SOURCE_DIR STREQUAL CMAKE_SOURCE_DIR)
    set(MAIN_PROJECT ON)
endif()

if (POLICY CMP0077)
    # Allow CMake 3.13+ to override options when using FetchContent / add_subdirectory.
    cmake_policy(SET CMP0077 NEW)
endif ()

option(TINYSPLINE_BUILD_EXAMPLES "Build TinySpline examples." ${MAIN_PROJECT})
option(TINYSPLINE_BUILD_TESTS "Build TinySpline tests." ${MAIN_PROJECT})
option(TINYSPLINE_BUILD_DOCS "Build TinySpline documentation." ${MAIN_PROJECT})
option(TINYSPLINE_INSTALL "Install CMake targets during install step." ${MAIN_PROJECT})

if(NOT DEFINED TINYSPLINE_OUTPUT_DIRECTORY)
	set(TINYSPLINE_OUTPUT_DIRECTORY
		${CMAKE_CURRENT_BINARY_DIR}/lib CACHE INTERNAL "")
endif()
add_subdirectory(src)
if(TINYSPLINE_BUILD_EXAMPLES)
	add_subdirectory(examples)
endif()
if(TINYSPLINE_BUILD_TESTS)
	include(CTest) # Must be included in top-level CMakeLists.txt.
	add_subdirectory(test)
endif()
if(TINYSPLINE_BUILD_DOCS)
	add_subdirectory(docs)
endif()
