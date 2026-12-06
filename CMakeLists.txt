cmake_minimum_required(VERSION 3.21)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_VISIBILITY_PRESET hidden)

project(ShowPosition VERSION 1.0.0)

# Gom hết file .cpp trong thư mục src
file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS src/*.cpp)

# Tạo thư viện mod
add_library(${PROJECT_NAME} SHARED ${SOURCES})

# Tự động tải Geode SDK (Đéo cần biến ENV)
include(FetchContent)
FetchContent_Declare(
    geode
    GIT_REPOSITORY https://github.com/geode-sdk/geode.git
    GIT_TAG main
)
FetchContent_MakeAvailable(geode)

# Setup mod
setup_geode_mod(${PROJECT_NAME})
