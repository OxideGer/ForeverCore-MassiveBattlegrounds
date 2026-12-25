# This file is part of the TrinityCore Project. See AUTHORS file for Copyright information
#
# This file is free software; as a special exception the author gives
# unlimited permission to copy and/or distribute it, with or without
# modifications, as long as this notice is preserved.

# Massive Battlegrounds: up to 40 players per team in Warsong Gulch and Arathi Basin.
# Off by default: build with -DBUILD_MASSIVE_BATTLEGROUNDS=1, then set MassiveBattlegrounds.Enable = 1.

option(BUILD_MASSIVE_BATTLEGROUNDS "Build the Massive Battlegrounds module (up to 40 players per team)" 0)
if(NOT BUILD_MASSIVE_BATTLEGROUNDS)
  return()
endif()

add_library(massive-battlegrounds STATIC)
CollectAndAddSourceFiles(massive-battlegrounds ${CMAKE_CURRENT_SOURCE_DIR}
  EXCLUDE
    ${CMAKE_CURRENT_SOURCE_DIR}/conf
    ${CMAKE_CURRENT_SOURCE_DIR}/tests
  HEADER_VISIBILITY PRIVATE)
target_link_libraries(massive-battlegrounds
  PRIVATE
    trinity-core-interface
  PUBLIC
    game-interface)
set_target_properties(massive-battlegrounds PROPERTIES FOLDER "server")

trinity_add_module(massive-battlegrounds AddSC_massive_battlegrounds
  CONFIGS
    ${CMAKE_CURRENT_SOURCE_DIR}/conf/massive_battlegrounds.conf.dist)

# Unit tests of the rules: target massive-battlegrounds-tests
if(BUILD_TESTING)
  add_executable(massive-battlegrounds-tests tests/MassiveBattlegroundsRules.cpp)
  target_include_directories(massive-battlegrounds-tests PRIVATE ${CMAKE_CURRENT_SOURCE_DIR} ${CMAKE_SOURCE_DIR}/tests)
  target_link_libraries(massive-battlegrounds-tests PRIVATE trinity-core-interface game-interface Catch2::Catch2WithMain)
  set_target_properties(massive-battlegrounds-tests PROPERTIES FOLDER "tests")
endif()
