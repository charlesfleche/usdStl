add_library(usdStl
  MODULE
  fileFormat.cpp
  fileFormat.h
  plugInfo.json
  stl_reader.h
)
target_link_libraries(usdStl
  usdGeom
)
target_include_directories(usdStl
  PRIVATE
  ${CMAKE_CURRENT_SOURCE_DIR}
)
# The generator expression prevents multi-config generators (Visual Studio)
# from adding a per-configuration sub-folder, so that the relative
# LibraryPath in plugInfo.json stays valid.
set_target_properties(usdStl
  PROPERTIES
    PREFIX ""
    LIBRARY_OUTPUT_DIRECTORY $<1:${CMAKE_CURRENT_BINARY_DIR}>
)

# Making plugInfo.json available to tests

configure_file(plugInfo.json ${CMAKE_CURRENT_BINARY_DIR}/usdStl/resources/plugInfo.json
  @ONLY
)

install(
  TARGETS usdStl
  LIBRARY DESTINATION .
)

install(
  FILES ${CMAKE_CURRENT_BINARY_DIR}/usdStl/resources/plugInfo.json
  DESTINATION usdStl/resources
)

add_subdirectory(testenv)
