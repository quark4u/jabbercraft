cmake_minimum_required(VERSION 4.0)
set(C_STANDARD 99)
project(jabbercraft)

find_package(glfw3 3.4 REQUIRED)
find_package(GLEW REQUIRED)
find_package(OpenGL REQUIRED)

file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/resources
    DESTINATION ${CMAKE_CURRENT_BINARY_DIR})

file(GLOB_RECURSE SOURCE_FILES "src/*.cpp" "external/stb_image.h")
add_executable(${PROJECT_NAME} ${SOURCE_FILES})
target_include_directories(${PROJECT_NAME} PUBLIC "src" ${GLEW_INCLUDE_DIRS})
target_link_libraries(${PROJECT_NAME} PRIVATE GLEW::GLEW GLEW::glew glfw OpenGL::GL)

