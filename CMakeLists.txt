cmake_minimum_required(VERSION 3.13)
project(productviewer)

add_library(${PROJECT_NAME}
	converter.c
	viewer.c
)

if (ANDROID)
	target_link_libraries(${PROJECT_NAME} PRIVATE
		GLESv2
	)
elseif (NOT IOS)
	if (APPLE OR WIN32)
		find_package(OpenGL REQUIRED)
		target_link_libraries(${PROJECT_NAME} PRIVATE
			OpenGL::GL
		)
		target_compile_definitions(OpenGL::GL INTERFACE
			GL_SILENCE_DEPRECATION
		)
	else ()
		find_package(PkgConfig REQUIRED)
		pkg_search_module(GLESv2 REQUIRED glesv2)
		target_include_directories(${PROJECT_NAME} PRIVATE
			${GLESv2_INCLUDE_DIRS}
		)
	endif ()
endif ()

if (CMAKE_SYSTEM_NAME MATCHES Linux)
	cmake_host_system_information(RESULT LINUX_DISTRO QUERY DISTRIB_ID)
endif ()

if (ANDROID)
	set(CMAKE_INSTALL_PREFIX ${CMAKE_SYSROOT}/usr)
elseif (${LINUX_DISTRO} MATCHES arch)
	set(CMAKE_INSTALL_PREFIX /usr)
endif ()

if (ANDROID OR EMSCRIPTEN)
	if (NOT EXISTS ${CMAKE_BINARY_DIR}/stb.zip)
		file(DOWNLOAD
			https://github.com/nothings/stb/archive/refs/heads/master.zip
			${CMAKE_BINARY_DIR}/stb.zip
		)
	endif ()
	file(ARCHIVE_EXTRACT
		INPUT ${CMAKE_BINARY_DIR}/stb.zip
		DESTINATION ${CMAKE_BINARY_DIR}
	)
	target_include_directories(${PROJECT_NAME} PRIVATE
		${CMAKE_BINARY_DIR}/stb-master
	)
elseif (APPLE)
	target_include_directories(${PROJECT_NAME} PRIVATE
		${CMAKE_ROOT}/../../include/stb
	)
else ()
	target_include_directories(${PROJECT_NAME} PRIVATE
		${CMAKE_INSTALL_PREFIX}/include/stb
	)
endif ()

if (NOT EXISTS ${CMAKE_BINARY_DIR}/tinyobjloader-c.zip)
	file(DOWNLOAD
		https://github.com/syoyo/tinyobjloader-c/archive/refs/heads/master.zip
		${CMAKE_BINARY_DIR}/tinyobjloader-c.zip
	)
endif ()
file(ARCHIVE_EXTRACT
	INPUT ${CMAKE_BINARY_DIR}/tinyobjloader-c.zip
	DESTINATION ${CMAKE_BINARY_DIR}
)
target_include_directories(${PROJECT_NAME} PRIVATE
	${CMAKE_BINARY_DIR}/tinyobjloader-c-master
)

include(GNUInstallDirs)
if (ANDROID)
	set(CMAKE_INSTALL_LIBDIR ${CMAKE_INSTALL_LIBDIR}/${CMAKE_LIBRARY_ARCHITECTURE}/${ANDROID_PLATFORM})
elseif (EMSCRIPTEN)
	set(CMAKE_INSTALL_LIBDIR ${CMAKE_INSTALL_LIBDIR}/wasm32-emscripten)
endif ()
install(TARGETS ${PROJECT_NAME} DESTINATION ${CMAKE_INSTALL_LIBDIR})
install(FILES productviewer.h TYPE INCLUDE)
install(DIRECTORY productviewer TYPE DATA)

set(CPACK_PACKAGE_NAME lib${PROJECT_NAME})
string(TIMESTAMP CPACK_PACKAGE_VERSION "%y.%m.%d" UTC)
set(CPACK_PACKAGE_VENDOR Darapsa)
set(DOMAIN_NAME darapsa.org)
set(CPACK_PACKAGE_CONTACT $ENV{USER}@${DOMAIN_NAME})
set(CPACK_PACKAGE_HOMEPAGE_URL https://${DOMAIN_NAME})
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "Portable 3D viewer using OpenGL ES 2")
set(CPACK_DEBIAN_PACKAGE_SECTION graphics)
set(CPACK_DEBIAN_PACKAGE_DEPENDS libgles2)
set(CPACK_RPM_PACKAGE_DESCRIPTION ${CPACK_PACKAGE_DESCRIPTION_SUMMARY})
set(CPACK_RPM_PACKAGE_LICENSE MIT)
set(CPACK_RPM_PACKAGE_REQUIRES libglvnd-gles)
set(CPACK_FREEBSD_PACKAGE_ORIGIN graphics/${CPACK_PACKAGE_NAME})
set(CPACK_FREEBSD_PACKAGE_DEPS graphics/libglvnd)
include(CPack)

if (${LINUX_DISTRO} MATCHES arch)
	configure_file(
		${CMAKE_SOURCE_DIR}/PKGBUILD.in
		${CMAKE_BINARY_DIR}/PKGBUILD
	)
endif ()
