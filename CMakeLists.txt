cmake_minimum_required(VERSION 3.11)
project(cppposit)

#set(SYSPROC arm)
if(SYSPROC MATCHES "arm")
  add_definitions (-D__arm__ )
ENDIF()

if(MSVC)
  if(CMAKE_CXX_FLAGS MATCHES "/W[0-4]")
    string(REGEX REPLACE "/W[0-4]" /WX "/W4" CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS}")
  else()
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} /W4 /WX")
  endif()
else()
  set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Werror -Wall -Wno-long-long   -pedantic")
endif()

add_definitions(--std=c++2b)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    add_compile_options(-Wno-deprecated-declarations)
endif()

include_directories(include)
find_package(PkgConfig REQUIRED)
pkg_check_modules(EIGEN3 REQUIRED eigen3)

include_directories(${EIGEN3_INCLUDE_DIRS})
add_definitions(${EIGEN3_CFLAGS_OTHER})

add_definitions(--std=c++2b)
include_directories(extern)

add_subdirectory(examples)

enable_testing()
add_subdirectory(tests)

# Install headers
install(DIRECTORY include/ DESTINATION include)
