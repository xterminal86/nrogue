set (TARGET_NAME dg-perm-tiles)
project (${TARGET_NAME})

# ==============================================================================

add_executable(${TARGET_NAME} main.cpp ${OBJLIB_LINK_NAME})
LinkShit(${TARGET_NAME})
