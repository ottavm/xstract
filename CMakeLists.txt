cmake_minimum_required(VERSION 3.16)

project(
    xstract
    VERSION "1.0"
    SPDX_LICENSE "BSD-3-Clause"
    HOMEPAGE_URL "github.com/ottavm/xstract"
    LANGUAGES C
)

set(PROJECT_AUTHOR "Murilo Reis <github.com/ottavm>")
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

configure_file(config.h.in config.h @ONLY)

add_executable(xstract)

add_custom_target(copy_compile_commands ALL
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
    "${CMAKE_BINARY_DIR}/compile_commands.json"
    "${CMAKE_SOURCE_DIR}/compile_commands.json"
    COMMENT "Copying compile_commands.json to project root..."
)

target_sources(xstract
    PRIVATE
        src/main.c
        src/extract.c
)

target_include_directories(xstract
    PRIVATE
        "${CMAKE_CURRENT_BINARY_DIR}"
        "${CMAKE_SOURCE_DIR}/include"
)

set_target_properties(xstract
    PROPERTIES
        C_STANDARD 99
        C_STANDARD_REQUIRED ON
        C_EXTENSIONS ON
)

target_compile_options(xstract
    PRIVATE
        "-O3"
        "-Wall"
        "-Wextra"
)

install(TARGETS xstract
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)

