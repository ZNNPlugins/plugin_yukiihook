cmake_minimum_required(VERSION 3.22.1)

set(YUKIIHOOK_LIBRARY_TYPE STATIC CACHE STRING "Embedded YukiIhook library type" FORCE)
set(YUKIIHOOK_PROFILE CORE CACHE STRING "Embedded YukiIhook feature profile" FORCE)
set(YUKIIHOOK_WERROR OFF CACHE BOOL "Do not promote embedded engine warnings" FORCE)
include("${CMAKE_CURRENT_SOURCE_DIR}/src/cmake/YukiIhookSources.cmake")

add_library(yukiihook STATIC ${YUKIIHOOK_SOURCES})
set_target_properties(yukiihook PROPERTIES
    POSITION_INDEPENDENT_CODE ON
    C_VISIBILITY_PRESET hidden
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN ON)
target_include_directories(yukiihook PUBLIC ${YUKIIHOOK_INCLUDE_DIRS})
target_compile_definitions(yukiihook PRIVATE ${YUKIIHOOK_EMBED_DEFINITIONS})
target_compile_features(yukiihook PRIVATE cxx_std_17)
target_compile_options(yukiihook PRIVATE -fno-exceptions -fno-rtti -funwind-tables)
target_link_libraries(yukiihook PRIVATE cxx::cxx)
