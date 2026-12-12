#=================== NESTEST ROM DOWNLOAD ==================#
set(NESTEST_ROM "${CMAKE_SOURCE_DIR}/roms/testing/nestest.nes")
set(NESTEST_ROM_URL "https://raw.githubusercontent.com/christopherpow/nes-test-roms/master/other/nestest.nes")
set(NESTEST_ROM_SHA256 "f67d55fd6b3cf0bad1cc85f1df0d739c65b53e79cecb7fea8f77ec0eadab0004")

if (NOT EXISTS ${NESTEST_ROM})
    message(STATUS "Downloading nestest ROM to ${NESTEST_ROM}")
    file(DOWNLOAD ${NESTEST_ROM_URL} ${NESTEST_ROM}
         EXPECTED_HASH SHA256=${NESTEST_ROM_SHA256}
         STATUS NESTEST_DOWNLOAD_STATUS)
    list(GET NESTEST_DOWNLOAD_STATUS 0 NESTEST_DOWNLOAD_CODE)
    if (NOT NESTEST_DOWNLOAD_CODE EQUAL 0)
        file(REMOVE ${NESTEST_ROM})
        message(WARNING "Could not download the nestest ROM (${NESTEST_DOWNLOAD_STATUS}). "
                        "Tests will fail until it is placed at ${NESTEST_ROM}")
    endif ()
endif ()

#================= MANUAL CPU VALIDATION ==================#
add_executable(cpu_tests cpu/CpuTests.cpp)
target_include_directories(cpu_tests PRIVATE ${INCLUDE_DIR})
target_link_libraries(cpu_tests PRIVATE nes_core)
target_link_libraries(cpu_tests PRIVATE Catch2::Catch2 Catch2::Catch2WithMain)
target_compile_definitions(cpu_tests PRIVATE TEST_ROM_PATH="${NESTEST_ROM}")

#======================== NESTEST =========================#
add_executable(nestest cpu/NesTest.cpp)
target_include_directories(nestest PRIVATE ${INCLUDE_DIR})
target_link_libraries(nestest PRIVATE nes_core)
target_link_libraries(nestest PRIVATE ines)
target_compile_definitions(nestest PRIVATE TEST_ROM_PATH="${NESTEST_ROM}")
target_link_libraries(nestest PRIVATE Catch2::Catch2 Catch2::Catch2WithMain)

#========================== PPU ===========================#
add_executable(ppu_tests ppu/PpuTests.cpp)
target_include_directories(ppu_tests PRIVATE ${INCLUDE_DIR})
target_link_libraries(ppu_tests PRIVATE nes_core)
target_link_libraries(ppu_tests PRIVATE Catch2::Catch2 Catch2::Catch2WithMain)
target_compile_definitions(ppu_tests PRIVATE TEST_ROM_PATH="${NESTEST_ROM}")

#===================== ENABLE TESTS =======================#
include(Catch)
include(CTest)
catch_discover_tests(cpu_tests)
catch_discover_tests(nestest)
catch_discover_tests(ppu_tests)

#===================== CTEST SUPPORT ======================#
enable_testing()
add_test(NAME cpu_tests COMMAND cpu_tests)
add_test(NAME nestest COMMAND nestest)
add_test(NAME ppu_tests COMMAND ppu_tests)
