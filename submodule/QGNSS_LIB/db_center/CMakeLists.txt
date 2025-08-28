
project (db_center VERSION 1.0.0 LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_INCLUDE_CURRENT_DIR ON)

include_directories(
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/../nmea
    )

file(GLOB src
    ${CMAKE_CURRENT_SOURCE_DIR}/*.cpp
    *.cpp
    *.c
    *.hpp
)

if(EXISTS ${inipath} AND EXISTS ${rcpath})
	set(COMPANY_NAME "Quectel" )
	set(PRODUCT_NAME    ${PROJECT_NAME})
	set(LegalCopyRight  "Copyright(C)  2023")
	CMake_Version(${inipath} ${rcpath})
	set(RCFile ${CMAKE_CURRENT_BINARY_DIR}/version.rc)
endif()

if(RCFile AND MSVC)
list(APPEND src ${RCFile})
endif()

#add_executable ("${PROJECT_NAME}-exe" ${src} ${source_file})
add_library(${PROJECT_NAME} STATIC ${src} ${source_file})

target_link_libraries(${PROJECT_NAME}
QG::sqlite
qgmi
)