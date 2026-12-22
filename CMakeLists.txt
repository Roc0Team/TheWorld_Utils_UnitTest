cmake_minimum_required(VERSION 3.21)

project(TheWorld_Utils_UnitTest LANGUAGES CXX)

if(NOT WIN32 AND NOT CMAKE_SYSTEM_NAME STREQUAL "Linux")
	message(FATAL_ERROR "TheWorld_Utils_UnitTest supports Windows and Linux.")
endif()

if(WIN32 AND NOT MSVC)
	message(FATAL_ERROR "TheWorld_Utils_UnitTest requires MSVC on Windows.")
endif()

if(NOT DEFINED THEWORLD_EXTERNAL_ROOT)
	set(THEWORLD_EXTERNAL_ROOT "${PROJECT_SOURCE_DIR}/..")
endif()
if(NOT DEFINED THEWORLD_LIB_DIR)
	set(THEWORLD_LIB_DIR "${THEWORLD_EXTERNAL_ROOT}/TheWorld_GDN_Viewer/x64")
endif()

if(TARGET TheWorld_Utils)
	set(_utils_link TheWorld_Utils)
else()
	set(_utils_debug "${THEWORLD_LIB_DIR}/TheWorld_Utils_d.lib")
	set(_utils_release "${THEWORLD_LIB_DIR}/TheWorld_Utils.lib")
	foreach(_library IN ITEMS "${_utils_debug}" "${_utils_release}")
		if(NOT EXISTS "${_library}")
			message(FATAL_ERROR "Required TheWorld_Utils library not found: ${_library}")
		endif()
	endforeach()
	set(_utils_link
		"$<$<CONFIG:Debug>:${_utils_debug}>"
		"$<$<CONFIG:Release>:${_utils_release}>")
endif()

add_executable(TheWorld_Utils_UnitTest
	pch.cpp
	TheWorld_Utils_UnitTest.cpp
)
target_include_directories(TheWorld_Utils_UnitTest PRIVATE
	"${THEWORLD_EXTERNAL_ROOT}/cmake"
	"${THEWORLD_EXTERNAL_ROOT}/TheWorld_Utils"
	"${THEWORLD_EXTERNAL_ROOT}/plog/include"
	"${THEWORLD_EXTERNAL_ROOT}/GSL/include"
	"${THEWORLD_EXTERNAL_ROOT}/eigen"
)
target_compile_features(TheWorld_Utils_UnitTest PRIVATE cxx_std_20)
target_compile_definitions(TheWorld_Utils_UnitTest PRIVATE
	"$<$<CONFIG:Debug>:_DEBUG>"
	"$<$<CONFIG:Release>:NDEBUG>"
)
if(WIN32)
	target_compile_definitions(TheWorld_Utils_UnitTest PRIVATE UNICODE _UNICODE)
endif()
target_link_libraries(TheWorld_Utils_UnitTest PRIVATE
	${_utils_link}
)
if(MSVC)
	target_compile_options(TheWorld_Utils_UnitTest PRIVATE /W3 /sdl /permissive- /Zc:__cplusplus /utf-8)
else()
	target_compile_options(TheWorld_Utils_UnitTest PRIVATE -Wno-unknown-pragmas)
endif()

set_target_properties(TheWorld_Utils_UnitTest PROPERTIES
	CXX_EXTENSIONS OFF
	PREFIX ""
	OUTPUT_NAME "TheWorld_Utils_UnitTest"
	DEBUG_POSTFIX "_d"
	RUNTIME_OUTPUT_DIRECTORY "${THEWORLD_LIB_DIR}/$<0:>"
	LIBRARY_OUTPUT_DIRECTORY "${THEWORLD_LIB_DIR}/$<0:>"
	ARCHIVE_OUTPUT_DIRECTORY "${THEWORLD_LIB_DIR}/$<0:>"
)
if(MSVC)
	set_target_properties(TheWorld_Utils_UnitTest PROPERTIES
		MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>DLL"
	)
endif()
if(UNIX AND NOT APPLE)
	set_target_properties(TheWorld_Utils_UnitTest PROPERTIES
		BUILD_RPATH "$ORIGIN"
		INSTALL_RPATH "$ORIGIN"
	)
endif()

enable_testing()
add_test(NAME TheWorld_Utils_UnitTest
	COMMAND "$<TARGET_FILE:TheWorld_Utils_UnitTest>")
