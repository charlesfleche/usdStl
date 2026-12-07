add_executable(testUsdStl
  testUsdStl.cpp
)
add_dependencies(testUsdStl
  usdStl
)
target_link_libraries(testUsdStl
  usdGeom
)
# Keep the executable next to the test data, also with multi-config generators.
set_target_properties(testUsdStl
  PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY $<1:${CMAKE_CURRENT_BINARY_DIR}>
)
configure_file(testUsdStl.usda ${CMAKE_CURRENT_BINARY_DIR}
  COPYONLY
)
configure_file(cube.stl ${CMAKE_CURRENT_BINARY_DIR}
  COPYONLY
)
configure_file(testUsdStlExpected.usda ${CMAKE_CURRENT_BINARY_DIR}/
  COPYONLY
)

add_test(NAME testUsdStl COMMAND testUsdStl)

if(WIN32)
  # Windows finds DLLs through PATH: add the USD, TBB and Python DLL folders.
  set(_test_path
    "${PXR_ROOT}/lib"
    "${PXR_ROOT}/bin"
    ${Python3_RUNTIME_LIBRARY_DIRS}
    "$ENV{PATH}"
  )
  string(REPLACE ";" "\\;" _test_path "${_test_path}")
  set_tests_properties(testUsdStl
    PROPERTIES
      ENVIRONMENT "PATH=${_test_path}"
  )
endif()
