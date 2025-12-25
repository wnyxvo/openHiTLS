# This file is part of the openHiTLS project.
#
# openHiTLS is licensed under the Mulan PSL v2.
# You can use this software according to the terms and conditions of the Mulan PSL v2.
# You may obtain a copy of Mulan PSL v2 at:
#
#     http://license.coscl.org.cn/MulanPSL2
#
# THIS SOFTWARE IS PROVIDED ON AN "AS IS" BASIS, WITHOUT WARRANTIES OF ANY KIND,
# EITHER EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO NON-INFRINGEMENT,
# MERCHANTABILITY OR FIT FOR A PARTICULAR PURPOSE.
# See the Mulan PSL v2 for more details.

cmake_minimum_required(VERSION 3.16 FATAL_ERROR)

project(openHiTLS)

# HiTLS_SOURCE_ROOT_DIR 为当前目录（ CMakeLists.txt 所在目录）
set(HiTLS_SOURCE_ROOT_DIR ${CMAKE_CURRENT_LIST_DIR})

if(DEFINED BUILD_DIR)
    set(HiTLS_BUILD_DIR ${BUILD_DIR})
else()
    # 编译输出目录
    set(HiTLS_BUILD_DIR ${HiTLS_SOURCE_ROOT_DIR}/build)
endif()

execute_process(COMMAND python3 ${HiTLS_SOURCE_ROOT_DIR}/configure.py -m --build_dir ${HiTLS_BUILD_DIR})

# 引入并执行 ${HiTLS_BUILD_DIR} 目录下的 modules.cmake 文件
include(${HiTLS_BUILD_DIR}/modules.cmake)

# 主要用于 make insatll
# CMAKE_INSTALL_PREFIX 是 CMake 内置变量，默认值通常是 /usr/local
# 将 ${HiTLS_SOURCE_ROOT_DIR}/include/ 目录下的所有 .h 头文件安装到系统的指定目录（通常是 ${CMAKE_INSTALL_PREFIX}/include/hitls/）
install(DIRECTORY ${HiTLS_SOURCE_ROOT_DIR}/include/
        DESTINATION ${CMAKE_INSTALL_PREFIX}/include/hitls/
        FILES_MATCHING PATTERN "*.h")
# FILES_MATCHING PATTERN "*.h"：只安装目录中匹配 *.h 模式的文件
