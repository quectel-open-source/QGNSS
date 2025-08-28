cmake_minimum_required(VERSION 3.8)

project(qgmi VERSION 1.0.2 LANGUAGES C)
set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_C_STANDARD 90) #c89/90
file(GLOB src ${CMAKE_CURRENT_SOURCE_DIR}/*.c
              ${CMAKE_CURRENT_SOURCE_DIR}/qgmirtklib/*.c
              ${CMAKE_CURRENT_SOURCE_DIR}/qgmilib/*.c
)
if(WIN32)
list(APPEND src ${CMAKE_CURRENT_SOURCE_DIR}/tool/qgmiserialport_win.c)
endif()
add_definitions(-DQGMI_BUILD_SHARED )

string(TIMESTAMP COMPILE_TIME %Y%m%d-%H%M%S)
set(BUILD_TIME    ${COMPILE_TIME})
#stage Beta/Release 
set(BUILD_STAGE   "Beta")
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/qgmiversion.h.in ${CMAKE_CURRENT_SOURCE_DIR}/qgmiversion.h)

add_library(${PROJECT_NAME} SHARED ${src})
add_executable(${PROJECT_NAME}_ctest ${src} ${CMAKE_CURRENT_SOURCE_DIR}/test/common_test.c)
add_executable(${PROJECT_NAME}_rtktest ${src} ${CMAKE_CURRENT_SOURCE_DIR}/test/rtk_test.c)
add_executable(${PROJECT_NAME}_ephtest ${src} ${CMAKE_CURRENT_SOURCE_DIR}/test/eph_test.c)
add_executable(${PROJECT_NAME}_qgctest ${src} ${CMAKE_CURRENT_SOURCE_DIR}/test/qgc_test.c)
#disable not use
#add_executable(${PROJECT_NAME}_androidtest ${src} ${CMAKE_CURRENT_SOURCE_DIR}/test/android_gnss_test.c)
add_executable(${PROJECT_NAME}_test_list ${src} ${CMAKE_CURRENT_SOURCE_DIR}/test/test_list.c)
if(NOT WIN32)
set(linklibs m)
else()
set(linklibs Winmm)
list(APPEND linklibs setupapi)
add_executable(${PROJECT_NAME}_serial_test ${src} ${CMAKE_CURRENT_SOURCE_DIR}/test/serial_test.c)
target_link_libraries(${PROJECT_NAME}_serial_test PUBLIC ${linklibs})
endif()

target_link_libraries(${PROJECT_NAME} PUBLIC ${linklibs})
target_link_libraries(${PROJECT_NAME}_ctest PUBLIC ${linklibs})
target_link_libraries(${PROJECT_NAME}_rtktest PUBLIC ${linklibs})
target_link_libraries(${PROJECT_NAME}_ephtest PUBLIC ${linklibs})
#disable not use target_link_libraries(${PROJECT_NAME}_androidtest PUBLIC ${linklibs})
target_link_libraries(${PROJECT_NAME}_test_list PUBLIC ${linklibs})
target_link_libraries(${PROJECT_NAME}_qgctest PUBLIC ${linklibs})
