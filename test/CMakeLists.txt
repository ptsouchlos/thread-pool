cmake_minimum_required(VERSION 3.25 FATAL_ERROR)

project(thread-pool-tests LANGUAGES CXX)

# Options
option(TEST_INSTALLED_VERSION "Test the version found by find_package" OFF)

# Dependencies and tools
include(../cmake/tools.cmake)
include(../cmake/CPM.cmake)

CPMAddPackage("gh:doctest/doctest@2.5.3")
CPMAddPackage(
  NAME Format.cmake
  VERSION 1.8.3
  GITHUB_REPOSITORY TheLartians/Format.cmake
  OPTIONS 
      # skip CMake formatting for now
      "FORMAT_SKIP_CMAKE YES"
      # path to exclude (optional, supports regular expressions)
      "CMAKE_FORMAT_EXCLUDE ${CMAKE_SOURCE_DIR}/cmake/CPM.cmake"
)

if(TEST_INSTALLED_VERSION)
    # testing the installed version, so we assume this is the top level CMakeLists.txt
    enable_testing()
    find_package(thread-pool REQUIRED)
endif()

# Create test binary
file(GLOB sources CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/source/*.cpp)
add_executable(${PROJECT_NAME} ${sources})
target_link_libraries(${PROJECT_NAME} doctest::doctest dp::thread-pool)

# gcov's counters are incremented non-atomically, so instrumenting the ThreadSanitizer binary
# with --coverage as well produces spurious data-race reports unrelated to the pool itself.
if(NOT TP_THREAD_SANITIZER)
    target_compile_options(
        ${PROJECT_NAME} PRIVATE $<$<COMPILE_LANG_AND_ID:CXX,GNU>:--coverage>
    )

    target_link_options(
        ${PROJECT_NAME} PRIVATE $<$<COMPILE_LANG_AND_ID:CXX,GNU>:--coverage>
    )
endif()

if(NOT WIN32 AND TP_THREAD_SANITIZER)
    message(STATUS "Setting thread sanitizer flags.")
    target_compile_options(
            ${PROJECT_NAME} PRIVATE $<$<COMPILE_LANG_AND_ID:CXX,GNU,Clang>:-fsanitize=thread -g>
    )
    target_link_options(
            ${PROJECT_NAME} PRIVATE $<$<COMPILE_LANG_AND_ID:CXX,GNU,Clang>:-fsanitize=thread>
    )
elseif("${CMAKE_CXX_COMPILER_ID}" MATCHES "MSVC" AND "${CMAKE_BUILD_TYPE}" MATCHES ".*Deb.*" )
    message(STATUS "Setting address sanitizer flags.")
    target_compile_options(
            ${PROJECT_NAME} PRIVATE $<$<COMPILE_LANG_AND_ID:CXX,MSVC>:/fsanitize=address>
    )
endif()

# Enable compiler warnings
if(NOT TEST_INSTALLED_VERSION)
    target_compile_options(
        ${PROJECT_NAME} PRIVATE $<$<COMPILE_LANG_AND_ID:CXX,Clang,GNU>:-Wall -Wpedantic -Wextra
                             -Werror -Wno-deprecated>
    )
    # GCC warns about std::hardware_destructive_interference_size in work_stealing_deque.h; the
    # option is unknown to clang.
    target_compile_options(
        ${PROJECT_NAME} PRIVATE $<$<COMPILE_LANG_AND_ID:CXX,GNU>:-Wno-interference-size>
    )
    target_compile_options(${PROJECT_NAME} PRIVATE $<$<COMPILE_LANG_AND_ID:CXX,MSVC>:/W4 /WX /wd4324>)
    target_compile_definitions(
        ${PROJECT_NAME} PRIVATE $<$<COMPILE_LANG_AND_ID:CXX,MSVC>:DOCTEST_CONFIG_USE_STD_HEADERS>
    )
endif()

include(${doctest_SOURCE_DIR}/scripts/cmake/doctest.cmake)
doctest_discover_tests(${PROJECT_NAME})
