cmake_minimum_required(VERSION 3.0.0)
project(ql_ntrip_server)
set(CMAKE_CXX_STANDARD 17)

set(BOOST_ROOT ${boostDir})

find_package(Boost 1.56 REQUIRED COMPONENTS date_time filesystem iostreams thread)

if(Boost_FOUND)
    message("--------Boost_FOUND-----------")
    message("Boost_LIBRARIES  ${Boost_LIBRARIES}")
    message("Boost_VERSION  ${Boost_VERSION}")
endif()

file(GLOB SOURCES *.cpp *.c)

add_executable(ql_ntrip_server ${SOURCES})
target_link_libraries(ql_ntrip_server ws2_32 ${Boost_LIBRARIES})


#add_library(ql_ntrip_server STATIC ntrip_server.cpp)

# 添加静态库生成
add_library(ntrip_server STATIC ntrip_server.cpp)

# 将 Boost 的头文件目录添加到 include 路径中
#target_include_directories(ql_ntrip_server PUBLIC ${Boost_INCLUDE_DIRS})

# 链接 Boost.Asio 库
target_link_libraries(ntrip_server PUBLIC ${Boost_LIBRARIES})
