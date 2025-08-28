project(sqlite3 LANGUAGES C)

set(CMAKE_INCLUDE_CURRENT_DIR ON)

file(GLOB src  ${CMAKE_CURRENT_SOURCE_DIR}/*.c)


add_library(${PROJECT_NAME} STATIC ${src})
add_library(QG::sqlite ALIAS ${PROJECT_NAME} )