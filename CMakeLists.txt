cmake_minimum_required(VERSION 3.12)

project(usdStl)

include(CTest)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(PXR_CONFIG_CMAKE ""
    CACHE
    STRING
    "Path to the pxrConfig.cmake file, located in the USD install folder by default."
)

# Let pxrConfig.cmake find its dependencies (TBB, MaterialX, ...) shipped
# with the USD distribution.
get_filename_component(PXR_ROOT "${PXR_CONFIG_CMAKE}" DIRECTORY)
list(APPEND CMAKE_PREFIX_PATH "${PXR_ROOT}")

include(${PXR_CONFIG_CMAKE})

if(NOT TARGET usdGeom)
  message(FATAL_ERROR "Cannot load the USD targets from ${PXR_CONFIG_CMAKE}")
endif()

add_subdirectory(src)
