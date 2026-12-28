cmake_minimum_required(VERSION 3.12)
set (CMAKE_CXX_STANDARD 17)
set (CMAKE_CXX_STANDARD_REQUIRED On)

#
# FYI: passing empty string to target_link_libraries() instead of an actual
# library does nothing, so tests will actually compile if project has STATIC_SDL
# on.
#
# ------------------------------------------------------------------------------
function (LinkShit targetName)
  if (USE_SDL)
    find_package(SDL2 REQUIRED)
    include_directories(${SDL2_INCLUDE_DIRS})

    if (WIN32)
      target_link_libraries(${targetName} ${MINGW32_LIBRARY}
                                          ${SDL2MAIN_LIBRARY}
                                          ${SDL2_LIBRARY})
    else()
      target_link_libraries(${targetName} ${SDL2_LIBRARIES})
    endif()

  else()
    find_package(Curses REQUIRED)
    include_directories(${CURSES_INCLUDE_DIRS})
    target_link_libraries(${targetName} ${CURSES_LIBRARIES})
  endif()
endfunction()
# ------------------------------------------------------------------------------

add_subdirectory(general-tests)
add_subdirectory(dg-tunneler)
add_subdirectory(dg-tunneler-bt)
add_subdirectory(dg-recbt)
add_subdirectory(dg-cellular)
add_subdirectory(dg-blob-tiles)
add_subdirectory(dg-bsp)
add_subdirectory(dg-perm-tiles)
add_subdirectory(dg-rooms)
add_subdirectory(dg-feature-rooms)
add_subdirectory(rooms-transform)
add_subdirectory(serialization)
add_subdirectory(name-gen)
add_subdirectory(bs-crypt)
add_subdirectory(savefile)
add_subdirectory(test-scene)
add_subdirectory(shadowcaster)
add_subdirectory(trie)
add_subdirectory(msg-scroll-buffer)
add_subdirectory(custom-hash)
add_subdirectory(bresenham-cached)
