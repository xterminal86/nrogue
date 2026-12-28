set (TARGET_NAME rooms-transform)
project (${TARGET_NAME})

# ==============================================================================

add_executable(${TARGET_NAME} main.cpp ${OBJLIB_LINK_NAME})
LinkShit(${TARGET_NAME})
