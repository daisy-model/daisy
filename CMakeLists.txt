cmake_minimum_required(VERSION 3.25)
project(
  daisy
  VERSION 7.2.0
  DESCRIPTION "Mechanistic simulation of agricultural fields"
  HOMEPAGE_URL https://daisy.ku.dk/
  LANGUAGES CXX C
)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
include(cmake/AddCoverageBuildType.cmake)

if(CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
  set_property(CACHE CMAKE_INSTALL_PREFIX PROPERTY VALUE "${CMAKE_BINARY_DIR}/daisy-${CMAKE_PROJECT_VERSION}")
endif()


# Make Daisy version available to version.C
add_definitions( -DDAISY_VERSION="${CMAKE_PROJECT_VERSION}" )
#set_source_files_properties(
#    src/object_model/version.C
#    PROPERTIES
#        COMPILE_DEFINITIONS DAISY_VERSION="${CMAKE_PROJECT_VERSION}"
#)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

option(BUILD_PYTHON "Set to ON to build python support" ON)
option(BUILD_DOC "Set to ON to build documentation" OFF)
option(BUILD_CXX_TESTS "Set to ON to build C++ tests" OFF)
option(USE_PROFILE "Set to ON to build for profiling" OFF)
option(MAKE_PORTABLE "Set to ON to make a generic build" OFF)

if (${BUILD_PYTHON})
  add_definitions( -DBUILD_PYTHON )
  include(cmake/python.cmake)
endif()

if (NOT CMAKE_BUILD_TYPE)
   SET(CMAKE_BUILD_TYPE Release
       CACHE STRING "Choose the type of build : None Debug Release RelWithDebInfo MinSizeRel Coverage."
       FORCE)
endif ()

add_compile_options(
  ${COMPILER_OPTIONS_WARNING}
  ${COMPILER_OPTIONS_NO_WARNING}
)

if (${OS} STREQUAL "macos")
  if(DEFINED ENV{HOMEBREW_PREFIX})
    set(HOMEBREW_PREFIX $ENV{HOMEBREW_PREFIX})
  else()
    message("HOMEBREW_PREFIX not set in environment. Defaulting to /usr/local")
    set(HOMEBREW_PREFIX /usr/local)
  endif()
  message("Using HOMEBREW_PREFIX = ${HOMEBREW_PREFIX}")
endif()

if(POLICY CMP0167)
  cmake_policy(SET CMP0167 OLD)
endif()

if (${OS} STREQUAL "linux" AND NOT DEFINED DAISY_FLATPAK)
  set(Boost_NO_BOOST_CMAKE ON)
  find_package(Boost 1.83 REQUIRED COMPONENTS filesystem)
  if(Boost_VERSION_STRING VERSION_GREATER_EQUAL 1.86)
    find_package(Boost 1.86 REQUIRED COMPONENTS filesystem process)
  endif()
else()
  find_package(Boost 1.90 REQUIRED CONFIG COMPONENTS filesystem process)
endif()
message(STATUS "Boost version: ${Boost_VERSION}")

SET(COMPILE_OPTIONS
  ${OS_OPTIONS}
  "$<$<CONFIG:RELEASE>:${COMPILER_OPTIONS_RELEASE}>"
  "$<$<CONFIG:COVERAGE>:${COMPILER_OPTIONS_COVERAGE}>"
  "$<$<BOOL:${USE_PROFILE}>:${COMPILER_OPTIONS_PROFILE}>"
  "$<IF:$<BOOL:${MAKE_PORTABLE}>,${COMPILER_OPTIONS_PORTABLE},${COMPILER_OPTIONS_NATIVE}>"
)

SET(LINKER_OPTIONS
  "$<$<CONFIG:COVERAGE>:${LINKER_OPTIONS_COVERAGE}>"
  "$<$<BOOL:${MAKE_PORTABLE}>:${LINKER_OPTIONS_PORTABLE}>"
)

if (${OS} STREQUAL "macos" OR ${OS} STREQUAL "mingw")
  set(DAISY_BIN_NAME daisy-bin)
else()
  set(DAISY_BIN_NAME daisy)
endif()

add_executable(${DAISY_BIN_NAME})
if (${OS} STREQUAL "mingw")
  include(cmake/MinGW.cmake)
elseif(${OS} STREQUAL "linux")
  include(cmake/Linux.cmake)
elseif(${OS} STREQUAL "macos")
  include(cmake/MacOS.cmake)
endif()

# Sources are added with target_sources in CMakeLists in the source tree
add_subdirectory(src)

# Add tools for python interface
add_subdirectory(tools)

# Packaging
# lib/ and sample/ contain .dai files that define functionality that should be installed
add_subdirectory(lib)
add_subdirectory(sample)

# General packaging stuff
include(cmake/Packaging.cmake)

# Source package
set(CPACK_SOURCE_GENERATOR "TGZ;ZIP")

if (${OS} STREQUAL "mingw")
  include(cmake/MinGWPackaging.cmake)
elseif (${OS} STREQUAL "linux")
  include(cmake/DebianPackaging.cmake)
elseif (${OS} STREQUAL "macos")
  include(cmake/MacOSPackaging.cmake)
endif()

include(CPack)

# Documentation
include(cmake/Doc.cmake)

# Test
# We do it last so we have access to variables set during build and packaging
include(CTest)
add_subdirectory(test)
