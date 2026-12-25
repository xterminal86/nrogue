cmake_minimum_required(VERSION 3.12)
set (TARGET_NAME nrogue)
set (OBJECT_LIB_NAME ${TARGET_NAME}-objlib)
set (OBJLIB_LINK_NAME $<TARGET_OBJECTS:${OBJECT_LIB_NAME}>)
set (CMAKE_CXX_STANDARD 17)
set (CMAKE_CXX_STANDARD_REQUIRED On)
project (${TARGET_NAME})

if (WIN32 AND NOT MSVC)
  message("Configuration: 'WIN32 AND NOT MSVC'")
  set (CMAKE_EXE_LINKER_FLAGS "-static-libgcc -static-libstdc++ -static")
endif()

# ==============================================================================

if (MSVC)
  message("Setting compile options for MSVC...")
  add_compile_options(/W1 /wd4927)
  add_definitions(-DMSVC_COMPILER)
  add_definitions(-D__PRETTY_FUNCTION__=__FUNCSIG__)
  # set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} /SUBSYSTEM:WINDOWS")
else()
  message("Setting compile options for gcc...")
  add_compile_options(-Wall
    # -Wextra checks for unused parameters,
    # so maybe enable in nearly completed stage of the project to cleanup stuff.
                      #-Wextra
                      -Wpedantic
                      -Wno-switch
                      -Wno-format
                      -Werror=return-type
                      -Wfatal-errors)
endif()

# ==============================================================================

option(USE_SDL "Build with SDL2" false)
option(BUILD_TESTS "Allow various test executables appear in targets list" false)

if (USE_SDL)
  add_definitions(-DUSE_SDL)

  option(STATIC_SDL "Link against static SDL2" false)
endif()

message("CMAKE_BUILD_TYPE = '${CMAKE_BUILD_TYPE}'")

if (${CMAKE_BUILD_TYPE} MATCHES Release)
  add_definitions(-DRELEASE_BUILD)
else()
  add_definitions(-DDEBUG_BUILD)
endif()

if (USE_SDL)
  if (NOT STATIC_SDL)
    find_package(SDL2 REQUIRED)
    message("--- Will link against dynamic SDL2")
    message("*** SDL2 library found at: '${SDL2_INCLUDE_DIRS}'")
    message("*** SDL2_LIBRARIES:        '${SDL2_LIBRARIES}'")
  else()
    message("--- Will build static version of SDL2")
    add_definitions(-DSTATIC_SDL)

    set(SDL_SHARED   OFF CACHE BOOL "" FORCE)
    set(SDL_STATIC   ON  CACHE BOOL "" FORCE)
    set(SDL_TEST     OFF CACHE BOOL "" FORCE)
    set(SDL_EXAMPLES OFF CACHE BOOL "" FORCE)

    add_subdirectory(third_party/SDL)
  endif()
else()
  find_package(Curses REQUIRED)
  message("*** curses library found at: '${CURSES_INCLUDE_DIRS}'")
  message("*** CURSES_LIBRARIES:        '${CURSES_LIBRARIES}'")
endif()

if (BUILD_TESTS)
  add_definitions(-DBUILD_TESTS)
endif()

# ==============================================================================

set(BUILD_VERSION_TEXT ${BUILD_VERSION_TEXT})
configure_file(version-config.h.in
                ${CMAKE_CURRENT_SOURCE_DIR}/src/extra/version-config.h
                @ONLY)

# ==============================================================================

include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/components)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/levels)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/states)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/subsystems)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/extra)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/core)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/ai)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/ai/types)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/dungeon-generators)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/behaviour-tree)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/src/behaviour-tree/tasks)

file(
  GLOB_RECURSE
  SOURCES
  LIST_DIRECTORIES false
  ${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp
  ${CMAKE_CURRENT_SOURCE_DIR}/src/*.h
)

list(
  REMOVE_ITEM
  SOURCES
  ${CMAKE_CURRENT_SOURCE_DIR}/src/main.cpp
)

if (${CMAKE_BUILD_TYPE} MATCHES Release)
  message("Release build")
  list(
    REMOVE_ITEM SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/src/states/dev-console.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/states/dev-console.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/subsystems/logger.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/subsystems/logger.h
  )
endif()

if (NOT BUILD_TESTS)
  list(
    REMOVE_ITEM SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/src/levels/map-level-test.h
    ${CMAKE_CURRENT_SOURCE_DIR}/src/levels/map-level-test.cpp
  )
endif()

list(SORT SOURCES)

#
# To allow sharing of object files since it's all the same shit anyway.
#
add_library(${OBJECT_LIB_NAME} OBJECT ${SOURCES})

if (USE_SDL)
  if (NOT STATIC_SDL)
    target_include_directories(${OBJECT_LIB_NAME} PUBLIC ${SDL2_INCLUDE_DIRS})
  else()
    target_include_directories(
      ${OBJECT_LIB_NAME}
      PUBLIC
      ${CMAKE_CURRENT_SOURCE_DIR}/third_party/SDL/include
    )
  endif()
else()
  target_include_directories(${OBJECT_LIB_NAME} PUBLIC ${CURSES_INCLUDE_DIRS})
endif()

# ==============================================================================

if (BUILD_TESTS)
  add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/tests)
endif()

# ==============================================================================

if (WIN32)
  add_executable(
    ${TARGET_NAME}
    # This gets rid of 'undefined reference to __cdecl main()' or something if
    # building in MS Visual Studio.
    WIN32
    ${CMAKE_CURRENT_SOURCE_DIR}/src/main.cpp
    ${OBJLIB_LINK_NAME}
  )
else()
  add_executable(
    ${TARGET_NAME}
    ${CMAKE_CURRENT_SOURCE_DIR}/src/main.cpp
    ${OBJLIB_LINK_NAME}
  )
endif()

if (STATIC_SDL)
  target_include_directories(
    ${TARGET_NAME}
    PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party/SDL/include
  )
endif()

if (USE_SDL)
  if (WIN32)
    if (NOT STATIC_SDL)
      target_link_libraries(
        ${TARGET_NAME}

        # This will be an empty string if you're building with MS compiler.
        ${MINGW32_LIBRARY}

        ${SDL2MAIN_LIBRARY}
        ${SDL2_LIBRARY}
      )
    else()
      target_link_libraries(
        ${TARGET_NAME}
        PUBLIC
        SDL2::SDL2main
        SDL2::SDL2-static
      )
    endif()
  else()
    if (NOT STATIC_SDL)
      target_link_libraries(${TARGET_NAME} PUBLIC ${SDL2_LIBRARIES})
    else()
      target_link_libraries(
        ${TARGET_NAME}
        PUBLIC
        SDL2::SDL2main
        SDL2::SDL2-static
      )
    endif()
  endif()
else()
  target_include_directories(${TARGET_NAME} PUBLIC ${CURSES_INCLUDE_DIRS})
  target_link_libraries(${TARGET_NAME} ${CURSES_LIBRARIES})
endif()
