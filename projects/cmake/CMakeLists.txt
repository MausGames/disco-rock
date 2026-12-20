cmake_minimum_required(VERSION 4.2)

set(BASE_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/../..)
set(ENGINE_DIRECTORY ${BASE_DIRECTORY}/../core-engine)

project(
    DiscoRock
    VERSION 1.3.0
    DESCRIPTION "Very simple endless-runner inspired by the 70s disco era"
    HOMEPAGE_URL "https://www.maus-games.at"
    LANGUAGES C CXX
)

include(${ENGINE_DIRECTORY}/projects/cmake/shared.cmake)
core_add_executable(DiscoRock)

target_sources(
    DiscoRock PRIVATE
    ${BASE_DIRECTORY}/../game-jolt-api-cpp-library/source/Base64.cpp
    ${BASE_DIRECTORY}/../game-jolt-api-cpp-library/source/MD5.cpp
    ${BASE_DIRECTORY}/../game-jolt-api-cpp-library/source/gjAPI.cpp
    ${BASE_DIRECTORY}/../game-jolt-api-cpp-library/source/gjDataItem.cpp
    ${BASE_DIRECTORY}/../game-jolt-api-cpp-library/source/gjNetwork.cpp
    ${BASE_DIRECTORY}/../game-jolt-api-cpp-library/source/gjScore.cpp
    ${BASE_DIRECTORY}/../game-jolt-api-cpp-library/source/gjTrophy.cpp
    ${BASE_DIRECTORY}/../game-jolt-api-cpp-library/source/gjUser.cpp
    ${BASE_DIRECTORY}/source/Background.cpp
    ${BASE_DIRECTORY}/source/Beverage.cpp
    ${BASE_DIRECTORY}/source/CombatText.cpp
    ${BASE_DIRECTORY}/source/First.cpp
    ${BASE_DIRECTORY}/source/Game.cpp
    ${BASE_DIRECTORY}/source/Interface.cpp
    ${BASE_DIRECTORY}/source/Menu.cpp
    ${BASE_DIRECTORY}/source/Online.cpp
    ${BASE_DIRECTORY}/source/Plate.cpp
    ${BASE_DIRECTORY}/source/Ray.cpp
    ${BASE_DIRECTORY}/source/Rock.cpp
    ${BASE_DIRECTORY}/source/Stage.cpp
    ${BASE_DIRECTORY}/source/Trap.cpp
    ${BASE_DIRECTORY}/source/application.cpp
    ${BASE_DIRECTORY}/source/main.cpp
)

target_include_directories(
    DiscoRock PRIVATE
    ${BASE_DIRECTORY}/../game-jolt-api-cpp-library/source
    ${BASE_DIRECTORY}/../game-jolt-api-cpp-library/libraries/include
)

if(CORE_EMSCRIPTEN)

else()

    target_link_libraries(
        DiscoRock PRIVATE
        -l:libcurl.so.4
    )

endif()