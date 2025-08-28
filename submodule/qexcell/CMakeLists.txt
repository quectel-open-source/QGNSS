cmake_minimum_required (VERSION 3.8)
project ("qexcell")
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_INCLUDE_CURRENT_DIR ON)
file(GLOB CurrentDirSrc ${CMAKE_CURRENT_SOURCE_DIR}/*.cpp)

set(CMAKE_INSTALL_PREFIX ${PROJECT_BINARY_DIR})
message("CMAKE_INSTALL_PREFIX: ${CMAKE_INSTALL_PREFIX}")
add_library (${PROJECT_NAME} STATIC
${CurrentDirSrc}
)

target_link_libraries(${PROJECT_NAME} 
  Qt5::Widgets
  Qt5::Gui
  Qt5::WebEngineWidgets
  )

