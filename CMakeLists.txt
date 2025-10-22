cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
project("libsarus")

# Set CMake variables
enable_testing()
set(CMAKE_VERBOSE_MAKEFILE OFF)
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} ${CMAKE_SOURCE_DIR}/cmake/modules)
set(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)
### Required for gcov (e.g., 'example.gcno' instead of 'example.cpp.gcno')
set(CMAKE_CXX_OUTPUT_EXTENSION_REPLACE 1)

message(STATUS "Installation directory: " ${CMAKE_INSTALL_PREFIX})

# Build statically-linked executables
if(NOT BUILD_SHARED_LIBS)
  set(CMAKE_FIND_LIBRARY_SUFFIXES ".a")
  set(CMAKE_LINK_SEARCH_START_STATIC TRUE)
  set(CMAKE_LINK_SEARCH_END_STATIC TRUE)
endif(NOT BUILD_SHARED_LIBS)

# Define CMake variables
option(ENABLE_UNIT_TESTS "Build unit tests." TRUE)
option(ENABLE_DEP_BUILD  "Build dependencies." TRUE)

# Sanity check
if(BUILD_SHARED_LIBS)
  if(NOT ENABLE_DEP_BUILD)
    message(FATAL_ERROR "Disabling dependency build is unsupported for a shared libsarus.")
  endif(NOT ENABLE_DEP_BUILD)
endif(BUILD_SHARED_LIBS)

if(ENABLE_UNIT_TESTS)
  if(NOT ENABLE_DEP_BUILD)
    message(FATAL_ERROR "Disabling dependency build is unsupported when unit tests are enabled.")
  endif(NOT ENABLE_DEP_BUILD)
endif(ENABLE_UNIT_TESTS)

# Set C++ standard
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Check and set dependencies
find_program(GIT_PATH git)
### Workaround: issue in linking 'boost::filesystem::detail::copy_file'
add_definitions(-DBOOST_NO_CXX11_SCOPED_ENUMS)

# Prepare dependencies
add_subdirectory(dep)

# Include headers
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/include)
include_directories(${LIBBOOST_INCLUDE_DIR})
include_directories(${CMAKE_SOURCE_DIR}/dep/rapidjson/include)

# Print version
execute_process(COMMAND ${GIT_PATH} describe --tags --dirty --always
                WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
                OUTPUT_VARIABLE LATEST_GIT_TAG
                OUTPUT_STRIP_TRAILING_WHITESPACE)
if(NOT LATEST_GIT_TAG)
    set(LATEST_GIT_TAG VERSION-NOT-AVAILABLE)
endif(NOT LATEST_GIT_TAG)
message(STATUS "libsarus version: " ${LATEST_GIT_TAG})

# Continue in subdirectories
add_subdirectory(src)
add_subdirectory(include)
if(${ENABLE_UNIT_TESTS})
  add_subdirectory(test)
endif(${ENABLE_UNIT_TESTS})
