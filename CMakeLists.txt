cmake_minimum_required(VERSION 3.25...4.5)

project(LAPACK95MKL LANGUAGES Fortran)

include(ExternalProject)

option(int64 "Use 64-bit integers for MKL interface" OFF)

if(NOT DEFINED ENV{MKLROOT})
  message(FATAL_ERROR "MKL not detected via MKLROOT environment variable")
endif()

if(CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
  set(CMAKE_INSTALL_PREFIX ${PROJECT_BINARY_DIR}/local CACHE PATH "Install prefix" FORCE)
endif()

message(STATUS "MKLROOT: ${MKLROOT}")

set(ENABLE_SYCL_COMPILER false)
set(ENABLE_LAPACK95 true)
if(int64)
  set(MKL_INTERFACE ilp64)
else()
  set(MKL_INTERFACE lp64)
endif()
find_package(MKL CONFIG REQUIRED)

# allows non-Intel compiler use
cmake_path(GET CMAKE_Fortran_COMPILER STEM FC)
message(STATUS "FC: ${FC}")

include(ExternalProject)

find_file(mkl_lapack95_makefile
NAMES makefile
HINTS ${MKL_ROOT} $ENV{MKLROOT}
PATH_SUFFIXES share/mkl/interfaces/lapack95 interfaces/lapack95
NO_DEFAULT_PATH
REQUIRED
)

cmake_path(GET mkl_lapack95_makefile PARENT_PATH srcdir)

message(STATUS "Intel MKL LAPACK95 Makefile: ${mkl_lapack95_makefile}")

if(WIN32)
  set(names nmake)
  set(opts install_dir=${CMAKE_INSTALL_PREFIX})
else()
  set(names gmake make)
  set(opts INSTALL_DIR=${CMAKE_INSTALL_PREFIX})
endif()

find_program(MAKE_EXECUTABLE
NAMES ${names}
NAMES_PER_DIR
DOC "Make"
REQUIRED
)

message(STATUS "MAKE_EXECUTABLE: ${MAKE_EXECUTABLE}")

# no -j in build command as nmake doesn't have a parallel flag
ExternalProject_Add(lapack95
SOURCE_DIR ${srcdir}
BINARY_DIR ${srcdir}
CONFIGURE_HANDLED_BY_BUILD true
CONFIGURE_COMMAND ""
BUILD_COMMAND ${MAKE_EXECUTABLE} libintel64 interface=${MKL_INTERFACE} FC=${FC} -f ${mkl_lapack95_makefile} ${opts}
INSTALL_COMMAND ""
USES_TERMINAL_BUILD true
)
