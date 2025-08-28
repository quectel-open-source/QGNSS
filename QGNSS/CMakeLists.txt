add_definitions(-DWIN32_LEAN_AND_MEAN)
file(GLOB CurrentDirSrc 
${CMAKE_CURRENT_SOURCE_DIR}/*.cpp
${CMAKE_CURRENT_SOURCE_DIR}/io/*.cpp
${CMAKE_CURRENT_SOURCE_DIR}/io/uart/*.cpp
)
#crash
set(CrashHead ${CMAKE_CURRENT_SOURCE_DIR}/crash)
file(GLOB CrashSrc ${CMAKE_CURRENT_SOURCE_DIR}/crash/*.cpp)

#通过rc文件 为程序注册显示版本信息

#COMPILE_TIME 编译时间
string(TIMESTAMP COMPILE_TIME %Y%m%d_%H%M%S)
set(build_time    ${COMPILE_TIME})
#stage发行状态 0 Beta 1 Release
set(build_stage   0)

include(Version.cmake)
set(ini_path ${CMAKE_CURRENT_SOURCE_DIR}/version.h.in)
set(rc_path ${CMAKE_CURRENT_SOURCE_DIR}/version.rc.in)
if(EXISTS ${ini_path} AND EXISTS ${rc_path})
	set(COMPANY_NAME "Quectel" )
	set(PRODUCT_NAME    ${PROJECT_NAME})
	set(LegalCopyRight  "Copyright(C)  2023 Quectel")
	CMake_Version(${ini_path} ${rc_path})
	set(RCFile ${CMAKE_CURRENT_BINARY_DIR}/version.rc)
endif()

if(RCFile AND MSVC)
list(APPEND CurrentDirSrc ${RCFile})
endif()

#main view 
set(view_dir ${CMAKE_CURRENT_SOURCE_DIR}/view)
file(GLOB view_src ${view_dir}/*.cpp)
file(GLOB view_ui ${view_dir}/*.ui)
#agnss
set(agnss_dir ${CMAKE_CURRENT_SOURCE_DIR}/agnss)
file(GLOB agnss_src ${agnss_dir}/*.cpp ${agnss_dir}/*.c)
file(GLOB agnss_ui ${agnss_dir}/*.ui)
    #file
#replay
set(replay_dir       ${view_dir}/menu/file/replay)
file(GLOB replay_src ${replay_dir}/*.cpp)
file(GLOB replay_ui  ${replay_dir}/*.ui)
#device 
set(device_dir       ${view_dir}/menu/device)
file(GLOB device_src ${device_dir}/*.cpp)
file(GLOB device_ui  ${device_dir}/*.ui)
##setting
#preferences
set(preferences_dir       ${view_dir}/menu/setting/preferences)
file(GLOB preferences_src ${preferences_dir}/*.cpp)
file(GLOB preferences_ui  ${preferences_dir}/*.ui)

# tools
set(tools_dir       ${view_dir}/menu/tools)
file(GLOB tools_src ${tools_dir}/*.cpp)
file(GLOB tools_ui  ${tools_dir}/*.ui)
    #qfirmwaredownload
set (qfirmwaredownload_dir   ${tools_dir}/qfirmwaredownload)
file(GLOB_RECURSE  qfirmwaredownload_src ${qfirmwaredownload_dir}/*.cpp)
file(GLOB_RECURSE  qfirmwaredownload_ui  ${qfirmwaredownload_dir}/*.ui)

    #CoordinateConverter
set (CoordinateConverter_dir       ${tools_dir}/CoordinateConverter)
file(GLOB CoordinateConverter_src ${CoordinateConverter_dir}/*.cpp)
file(GLOB CoordinateConverter_ui  ${CoordinateConverter_dir}/*.ui)
    #NMEAConvertKML
set (NMEAConvertKML_dir       ${tools_dir}/NMEAConvertKML)
file(GLOB NMEAConvertKML_src ${NMEAConvertKML_dir}/*.cpp ${NMEAConvertKML_dir}/*.cc)
file(GLOB NMEAConvertKML_ui  ${NMEAConvertKML_dir}/*.ui)
    #NTRIP
set (NTRIP_dir       ${tools_dir}/NTRIP)
file(GLOB NTRIP_src ${NTRIP_dir}/*.cpp ${NTRIP_dir}/Qt-AES/*.cpp)#${NTRIP_dir}/*.lib ${NTRIP_dir}/*.pro
file(GLOB NTRIP_ui  ${NTRIP_dir}/*.ui)
    #NTRIP_Caster
#set (NTRIP_Caster_dir      ${tools_dir}/NTRIP_Caster)
#file(GLOB NTRIP_Caster_src ${NTRIP_Caster_dir}/*.cpp )
#file(GLOB NTRIP_Caster_ui  ${NTRIP_Caster_dir}/*.ui)
    #QGNSSLog
set (QGNSSLog_dir       ${tools_dir}/QGNSSLog)
file(GLOB QGNSSLog_src ${QGNSSLog_dir}/*.cpp)
file(GLOB QGNSSLog_ui  ${QGNSSLog_dir}/*.ui)
#MapWeb
set(MapWeb_dir       ${view_dir}/menu/view/MapWeb)
file(GLOB MapWeb_src ${MapWeb_dir}/*.cpp)
file(GLOB MapWeb_ui  ${MapWeb_dir}/*.ui)
#StatusBar
set(StatusBar_dir       ${view_dir}/StatusBar)
file(GLOB StatusBar_src ${StatusBar_dir}/*.cpp)
file(GLOB StatusBar_ui  ${StatusBar_dir}/*.ui)
#SKY
set(SKY_dir       ${view_dir}/menu/view/Sky)
file(GLOB SKY_src ${SKY_dir}/*.cpp)
file(GLOB SKY_ui  ${SKY_dir}/*.ui)
#SignalLevel
set(SignalLevel_dir       ${view_dir}/menu/view/SignalLevel)
file(GLOB SignalLevel_src ${SignalLevel_dir}/*.cpp)
file(GLOB SignalLevel_ui  ${SignalLevel_dir}/*.ui)
#ConfigurationView
set(ConfigurationView_dir       ${view_dir}/menu/view/ConfigurationView)
file(GLOB ConfigurationView_src ${ConfigurationView_dir}/*.cpp)
file(GLOB ConfigurationView_ui  ${ConfigurationView_dir}/*.ui)
#point_one
set(point_one_common_dir       ${view_dir}/menu/view/ConfigurationView/point_one/fusion_engine/common)
file(GLOB point_one_common_src ${point_one_common_dir}/*.cc)
#
set(point_one_messages_dir       ${view_dir}/menu/view/ConfigurationView/point_one/fusion_engine/messages)
file(GLOB point_one_messages_src ${point_one_messages_dir}/*.cc)
#
set(point_one_parsers_dir       ${view_dir}/menu/view/ConfigurationView/point_one/fusion_engine/parsers)
file(GLOB point_one_parsers_src ${point_one_parsers_dir}/*.cc)
#
set(point_one_rtcm_dir       ${view_dir}/menu/view/ConfigurationView/point_one/rtcm)
file(GLOB point_one_rtcm_src ${point_one_rtcm_dir}/*.cc)

#DeviationMap
set(DeviationMap_DIR       ${view_dir}/menu/view/DeviationMap)
file(GLOB DeviationMap_src ${DeviationMap_DIR}/*.cpp)
file(GLOB DeviationMap_ui  ${DeviationMap_DIR}/*.ui)

#InstrumentPanel
set(InstrumentPanel_DIR       ${view_dir}/menu/view/InstrumentPanel)
file(GLOB InstrumentPanel_src ${InstrumentPanel_DIR}/*.cpp)
file(GLOB InstrumentPanel_ui  ${InstrumentPanel_DIR}/*.ui)

#Data
set(Data_DIR       ${view_dir}/menu/view/Data)
file(GLOB Data_src ${Data_DIR}/*.cpp)
file(GLOB Data_ui  ${Data_DIR}/*.ui)
## help/about
# about
set(about_DIR       ${view_dir}/menu/help/about)
file(GLOB about_src ${about_DIR}/*.cpp)
file(GLOB about_ui  ${about_DIR}/*.ui)

# IMU
set(imu_dir ${CMAKE_CURRENT_SOURCE_DIR}/imu)
file(GLOB imu_src ${imu_dir}/*.cpp ${imu_dir}/*.c)
file(GLOB imu_ui ${imu_dir}/*.ui)
# 通过Ui文件生成对应的头文件
QT5_WRAP_UI(wrap_files 
${device_ui}
${view_ui}
${StatusBar_ui}
${tools_ui}
${CoordinateConverter_ui}
${NTRIP_ui}
${NMEAConvertKML_ui}
${QGNSSLog_ui}
${MapWeb_ui}
${SKY_ui}
${SignalLevel_ui}
${ConfigurationView_ui}
${DeviationMap_ui}
${InstrumentPanel_ui}
${replay_ui}
${Data_ui}
${preferences_ui}
${about_ui}
${agnss_ui}
${qfirmwaredownload_ui}
${imu_ui}
)
#resources
set(resource_dir ${CMAKE_CURRENT_SOURCE_DIR}/res)
file(GLOB resource_files  ${resource_dir}/*.qrc)

#添加qrc资源
qt5_add_resources(qrc_files ${resource_files})
#添加资源 cmake 分组显示
SOURCE_GROUP(resource FILES ${resource_files})

SOURCE_GROUP(main_ui FILES ${view_ui})
SOURCE_GROUP(replay_ui FILES ${replay_ui})
SOURCE_GROUP(device_ui FILES ${device_ui})
SOURCE_GROUP(tools_ui FILES ${tools_ui})
SOURCE_GROUP(CoordinateConverter_ui FILES ${CoordinateConverter_ui})
SOURCE_GROUP(NTRIP_ui FILES ${NTRIP_ui})
SOURCE_GROUP(NMEAConvertKML_ui FILES ${NMEAConvertKML_ui})
SOURCE_GROUP(QGNSSLog_ui FILES ${QGNSSLog_ui})
SOURCE_GROUP(MapWeb_ui FILES ${MapWeb_ui})
SOURCE_GROUP(SKY_ui FILES ${SKY_ui})
SOURCE_GROUP(StatusBar_ui FILES ${StatusBar_ui})
SOURCE_GROUP(SignalLevel_ui FILES ${SignalLevel_ui})
SOURCE_GROUP(ConfigurationView_ui FILES ${ConfigurationView_ui})
SOURCE_GROUP(Data_ui FILES ${Data_ui})
SOURCE_GROUP(preferences_ui FILES${preferences_ui})
SOURCE_GROUP(about_ui FILES${about_ui})
SOURCE_GROUP(qfirmwaredownload_ui FILES${qfirmwaredownload_ui})
########################
link_directories(${NTRIP_dir}/cmcc_sdk_win/64 )
if(CMAKE_BUILD_TYPE EQUAL "Debug")
set(NTRIP_LIB )
else()
set(NTRIP_LIB libcmcc_sdk)
# 在此处添加 源文件
add_executable (${PROJECT_NAME} ${WIN}
${CrashSrc}
${CurrentDirSrc}
${qsscom_src}
${device_src}
${wrap_files}
${qrc_files}
${view_src}
${tools_src}
${MapWeb_src}
${SKY_src}
${StatusBar_src}
${SignalLevel_src}
${ConfigurationView_src}
${point_one_common_src}
${point_one_messages_src}
${point_one_messages_src}
${point_one_rtcm_src}
${CoordinateConverter_src}
${NMEAConvertKML_src}
${DeviationMap_src}
${InstrumentPanel_src}
${QGNSSLog_src}
${replay_src}
${Data_src}
${preferences_src}
${about_src}
${agnss_src}
${NTRIP_src}
${qfirmwaredownload_src}
${imu_src}
#${NTRIP_Caster_src}
)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/DevRuntimeEnv)

endif()
# 此处 添加include 文件路径
include_directories(
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/io
    ${CMAKE_CURRENT_SOURCE_DIR}/io/uart
    ${QGNSS_LIB_DIR}
    ${QGNSS_LIB_DIR}/spdlog/include
	${BreakpadHeads}
    ${QGMI_DIR}
    ${AISG_DIR}
    ${DB_CENTER_DIR}
    ${IO_DIR}
    ${UART_DIR}
    ${RTKLIB_DIR}
    ${qsscom_hdr_path}
    ${view_dir}
    ${tools_dir}
    ${CoordinateConverter_dir}
    ${NTRIP_dir}
    ${NTRIP_Caster_dir}
    ${NMEAConvertKML_dir}
    ${QGNSSLog_dir}
    ${subviews_dir}
    ${device_dir}
    ${MapWeb_DIR}
    ${SKY_DIR}
    ${StatusBar_dir}
    ${SignalLevel_DIR}
    ${ConfigurationView_dir}
    ${point_one_common_dir}
    ${point_one_messages_dir}
    ${point_one_messages_dir}
    ${point_one_rtcm_dir}
    ${QEXCELL_DIR}
    ${DeviationMap_DIR}
    ${InstrumentPanel_DIR}
    ${replay_dir}
    ${Data_DIR}
    ${preferences_dir}
    ${about_DIR}
    ${agnss_dir}
    ${NTRIP_SERVER_DIR}
    ${qfirmwaredownload_dir}
    ${imu_dir}
)
#//此处添加 链接库
target_link_libraries(${PROJECT_NAME} 
  Qt5::Widgets
  Qt5::Gui
  Qt5::WebEngineWidgets
  Qt5::Sql
  Qt5::Svg
  Qt5::SerialPort
  db_center
 ${NTRIP_LIB}
  Qt5::AxContainer
  qgmi
  ntrip_server
  breakpad
  )

  
set(CMAKE_INSTALL_PREFIX ${QGNSS_INSTALL_DIR})
set(WINDEPLOYQT_DIR ${Qt5Dir}/bin)
message("CMAKE_INSTALL_PREFIX ${CMAKE_INSTALL_PREFIX}")


#安装库 把动态库资源整合
    #拷贝firmware环境到安装目录
install(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/res/dev/firmware DESTINATION ${CMAKE_INSTALL_PREFIX}/${CMAKE_BUILD_TYPE}/bin  FILES_MATCHING PATTERN "*")
install(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/res/dev/usbDrive DESTINATION ${CMAKE_INSTALL_PREFIX}/${CMAKE_BUILD_TYPE}/bin  FILES_MATCHING PATTERN "*")
INSTALL(TARGETS ${PROJECT_NAME}  qgmi 
	   CONFIGURATIONS Debug
       RUNTIME DESTINATION ${CMAKE_INSTALL_PREFIX}/${CMAKE_BUILD_TYPE}/bin
       LIBRARY DESTINATION ${CMAKE_INSTALL_PREFIX}/${CMAKE_BUILD_TYPE}/lib
       ARCHIVE DESTINATION ${CMAKE_INSTALL_PREFIX}/${CMAKE_BUILD_TYPE}/lib
)
INSTALL(TARGETS ${PROJECT_NAME}  qgmi 
	   CONFIGURATIONS Release
       RUNTIME DESTINATION ${CMAKE_INSTALL_PREFIX}/${CMAKE_BUILD_TYPE}/bin
       LIBRARY DESTINATION ${CMAKE_INSTALL_PREFIX}/${CMAKE_BUILD_TYPE}/lib
       ARCHIVE DESTINATION ${CMAKE_INSTALL_PREFIX}/${CMAKE_BUILD_TYPE}/lib
)
install(CODE "execute_process(COMMAND ${WINDEPLOYQT_DIR}/windeployqt.exe ${CMAKE_INSTALL_PREFIX}/${CMAKE_BUILD_TYPE}/bin/${PROJECT_NAME}.exe)")
# pyinstaller E:\tools\QGNSS\submodule\ql_ntrip\src\use_with_windows.py -n ntrip_caster --distpath /path/to/destination myscript.py
message("-----------------------Project Root Directory: ${CMAKE_SOURCE_DIR}")
install(CODE "execute_process(COMMAND pyinstaller ${CMAKE_SOURCE_DIR}/submodule/ql_ntrip/src/use_with_windows.py --version-file=${CMAKE_SOURCE_DIR}/submodule/ql_ntrip/file_version_info.txt -n ntrip_caster --distpath ${CMAKE_INSTALL_PREFIX}/${CMAKE_BUILD_TYPE}/bin/  -y)")