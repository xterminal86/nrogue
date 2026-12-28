set (TARGET_NAME test-scene)
project (${TARGET_NAME})

# ==============================================================================

if (WIN32)
  add_executable(${TARGET_NAME} WIN32 main.cpp ${OBJLIB_LINK_NAME})
else()
  add_executable(${TARGET_NAME} main.cpp ${OBJLIB_LINK_NAME})
endif()

LinkShit(${TARGET_NAME})
