cmake_minimum_required(VERSION 3.25)
project(pravaha
    VERSION 0.1.0
    DESCRIPTION "Userspace TCP/IP stack with QUIC-lite transport and pluggable congestion control"
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_compile_options(
    -Wall -Wextra -Wpedantic
    -Werror
    -Wno-unused-parameter
    -fsanitize=address,undefined
)
add_link_options(-fsanitize=address,undefined)

include_directories(${PROJECT_SOURCE_DIR}/include)

# Core library
# add_library(pravaha_core
#     src/core/buffer.cpp
#     src/core/checksum.cpp
#     src/core/log.cpp
#     src/device/tap.cpp
#     src/link/ethernet.cpp
#     src/event/loop.cpp
#     src/diag/pcap.cpp
# )
# target_include_directories(pravaha_core PUBLIC include)

# Testing
option(PRAVAHA_BUILD_TESTS "Build tests" ON)
if(PRAVAHA_BUILD_TESTS)
    enable_testing()
    # find_package(GTest REQUIRED)
    # add_subdirectory(tests)
endif()

# Apps
# add_subdirectory(apps)
