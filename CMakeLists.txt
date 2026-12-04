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

set(MKL_THREADING sequential)
set(ENABLE_SYCL_COMPILER false)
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
  set(LAPACK95_LIB_DIR ${CMAKE_INSTALL_PREFIX}/lib)
else()
  set(names gmake make)
  set(opts INSTALL_DIR=${CMAKE_INSTALL_PREFIX} mod95=lapack95.mod)
  set(LAPACK95_LIB_DIR ${CMAKE_INSTALL_PREFIX}/lib/intel64)
endif()

find_program(MAKE_EXECUTABLE
NAMES ${names}
NAMES_PER_DIR
DOC "Make"
REQUIRED
)

message(STATUS "MAKE_EXECUTABLE: ${MAKE_EXECUTABLE}")

set(LAPACK95_LIBRARY ${LAPACK95_LIB_DIR}/${CMAKE_STATIC_LIBRARY_PREFIX}mkl_lapack95_${MKL_INTERFACE}${CMAKE_STATIC_LIBRARY_SUFFIX})
set(LAPACK95_INCLUDE_DIR "${CMAKE_INSTALL_PREFIX}/include/mkl/intel64/${MKL_INTERFACE}")

# no -j in build command since:
# * nmake doesn't have a parallel flag
# * GNU Make errors due to dependency ordering issue in the old makefile
ExternalProject_Add(lapack95_proj
SOURCE_DIR ${srcdir}
BINARY_DIR ${srcdir}
CONFIGURE_HANDLED_BY_BUILD true
BUILD_BYPRODUCTS ${LAPACK95_LIBRARY}
CONFIGURE_COMMAND ""
BUILD_COMMAND ${MAKE_EXECUTABLE} libintel64 interface=${MKL_INTERFACE} FC=${FC} -f ${mkl_lapack95_makefile} ${opts}
INSTALL_COMMAND ""
TEST_COMMAND ""
USES_TERMINAL_BUILD true
)

file(MAKE_DIRECTORY ${LAPACK95_INCLUDE_DIR})
# avoids missing directory error on defining imported target

add_library(lapack95 INTERFACE IMPORTED)
set_target_properties(lapack95 PROPERTIES
  INTERFACE_INCLUDE_DIRECTORIES "${LAPACK95_INCLUDE_DIR}"
  INTERFACE_LINK_LIBRARIES "${LAPACK95_LIBRARY}"
  INTERFACE_COMPILE_DEFINITIONS "$<IF:$<BOOL:${int64}>,MKL_ILP64,MKL_LP64>"
)
target_link_libraries(lapack95 INTERFACE MKL::MKL)
add_dependencies(lapack95 lapack95_proj)

# LAPACK95 test problem using our just built lapack95

enable_testing()

add_executable(gbsv EXAMPLES1/la_gbsv_example.F90)
target_link_libraries(gbsv PRIVATE lapack95)

add_test(NAME gbsv COMMAND gbsv)
set_property(TEST gbsv PROPERTY WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/EXAMPLES1)

file(GENERATE OUTPUT .gitignore CONTENT "*")
