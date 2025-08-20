cmake_minimum_required(VERSION 3.10.0)
project(test1 VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED True)

SET(CMAKE_BUILD_TYPE Debug) #Debug模式
#SET(CMAKE_BUILD_TYPE Release)

#add_executable(test1 main.cpp)

# 启用测试
include(CTest)
enable_testing()

#设置可执行文件与链接库保存的路径
set(EXECUTABLE_OUTPUT_PATH ${PROJECT_SOURCE_DIR}/bin)
set(LIBRARY_OUTPUT_PATH ${PROJECT_SOURCE_DIR}/lib)

# 设置头文件目录，使得系统可以找到对应的头文件
include_directories(
    ${PROJECT_SOURCE_DIR}/inc #自己目录的头文件
    ${EIGEN3_INCLUDE_DIR}     #其他系统目录的头文件
    ${Pangolin_INCLUDE_DIR}
)

#add_executable(my src/main.c src/test.c)

#扫描src目录下的所有C文件
aux_source_directory(src SRC_FILES)

#生成可执行文件
add_executable(main ${SRC_FILES})

set(CPACK_PROJECT_NAME ${PROJECT_NAME})
set(CPACK_PROJECT_VERSION ${PROJECT_VERSION})

#配置cmake项目c语言的版本 99
set(CMAKE_C_STANDRAD 99)

#设置交叉编译器的位置
set(CMAKE_C_COMPILER gcc)
include(CPack)
