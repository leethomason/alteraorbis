cmake_minimum_required(VERSION 3.28)
include(FetchContent)
cmake_policy(SET CMP0135 NEW)
cmake_policy(SET CMP0091 NEW)

project(altera)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

# FIXME: windws & MSVC only
FetchContent_Declare(
    SDL2
    URL         https://github.com/libsdl-org/SDL/releases/download/release-2.30.3/SDL2-devel-2.30.3-VC.zip
)
FetchContent_MakeAvailable(SDL2)

if(MSVC)
  add_compile_options(/W4)
else()
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

file(GLOB IMPORTERS_SRC "importers/*.cpp" "importers/*.c")
file(GLOB IMPORTERS_HEADERS "importers/*.h")
file(GLOB BUILDERS_SRC "builder/*.cpp" "builder/*.c")
file(GLOB BUILDERS_HEADERS "builder/*.h")
file(GLOB GRINLIZ_SRC "grinliz/*.cpp")
file(GLOB GRINLIZ_HEADERS "grinliz/*.h")
file(GLOB SHARED_SRC "shared/*.cpp" "shared/*.c")
file(GLOB SHARED_HEADERS "shared/*.h")

set(TINYXML2 "tinyxml2/tinyxml2.cpp" "tinyxml2/tinyxml2.h")
set(FASTLZ "fastlz/fastlz.c" "fastlz/fastlz.h")
set(MARKOV "markov/markov.cpp" "markov/markov.h")
set(XARCHIVE "xarchive/glstreamer.cpp" "xarchive/glstreamer.h" "xarchive/squisher.cpp" "xarchive/squisher.h")

list(APPEND CMAKE_PREFIX_PATH ${sdl2_SOURCE_DIR}/cmake ${sdl2_image_SOURCE_DIR}/cmake ${sdl2_ttf_SOURCE_DIR}/cmake)
find_package(SDL2 REQUIRED)

  #FIXME: windws & MSVC only
  # Gettnig the SDL2/SDL.h working is a giant PITA. I don't see how to do that at all
  # with the given directory structure. Create a duplicate header directory that can
  # be included in the project.
  file(COPY ${SDL2_INCLUDE_DIRS}/SDL.h DESTINATION ${FETCHCONTENT_BASE_DIR}/SDL2/SDL2)

  # ------- builder -------------

add_executable(builder 
    ${IMPORTERS_SRC} ${IMPORTERS_HEADERS} 
    ${BUILDERS_SRC} ${BUILDERS_HEADERS}
    ${GRINLIZ_SRC} ${GRINLIZ_HEADERS}
    ${TINYXML2}
    ${SHARED_SRC} ${SHARED_HEADERS}
    ${SDL2_INCLUDE_DIRS}              # Reasonable place
    ${FETCHCONTENT_BASE_DIR}/SDL2     # Duplicate of SDL2_INCLUDE_DIRS in a weird but required place
    ${XARCHIVE}
    ${FASTLZ}
    ${MARKOV}
)

target_link_libraries(builder SDL2::SDL2main)
target_link_libraries(builder SDL2::SDL2)
set_target_properties(builder PROPERTIES VS_DEBUGGER_WORKING_DIRECTORY "..")


#target_include_directories(lurp_lib PRIVATE src   
#)
#set_target_properties(lurp_lib PROPERTIES MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")

if (MSVC)
  # FIXME: windws & MSVC only
  # copy the dll to the working directory
  file(COPY ${sdl2_SOURCE_DIR}/lib/x64/SDL2.dll DESTINATION ${CMAKE_HOME_DIRECTORY})
  #file(COPY ${sdl2_image_SOURCE_DIR}/lib/x64/SDL2_image.dll DESTINATION ${CMAKE_HOME_DIRECTORY})
  #file(COPY ${sdl2_ttf_SOURCE_DIR}/lib/x64/SDL2_ttf.dll DESTINATION ${CMAKE_HOME_DIRECTORY})
endif()