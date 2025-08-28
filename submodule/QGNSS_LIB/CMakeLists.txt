
cmake_minimum_required (VERSION 3.8)
project (QGNSS_LIB VERSION 1.0.1 LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_INCLUDE_CURRENT_DIR ON)

include_directories(
	${CMAKE_CURRENT_SOURCE_DIR}
)

file(GLOB source_file
	*.cpp
)

#config version
include(Version.cmake)
set(inipath "${CMAKE_CURRENT_SOURCE_DIR}/version.h.in")
set(rcpath "${CMAKE_CURRENT_SOURCE_DIR}/version.rc.in")

#COMPILE_TIME
string(TIMESTAMP COMPILE_TIME %Y%m%d_%H%M%S)
set(build_time    ${COMPILE_TIME})
#stage Beta/Release
set(build_stage   "Beta")

add_subdirectory (qgmi)
add_subdirectory (aisg)
add_subdirectory (sqlite3)
add_subdirectory (db_center)
