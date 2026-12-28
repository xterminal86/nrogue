set (TARGET_NAME bresenham-cached)
project (${TARGET_NAME})

# ==============================================================================

add_executable(${TARGET_NAME} main.cpp ${OBJLIB_LINK_NAME})
LinkShit(${TARGET_NAME})

