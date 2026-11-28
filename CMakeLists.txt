cmake_minimum_required(VERSION 3.16)
# The wrappers take their bundle version from PROJECT_VERSION and the plug-in
# reports src/version.hpp, so read the header here and keep one source of
# truth.  A hard-coded project version left the AU/VST3 announcing the previous
# release after a bump, which is also what makes a host keep its cached copy.
file(STRINGS "${CMAKE_CURRENT_SOURCE_DIR}/src/version.hpp" _suite_version_line
     REGEX "(kVersion[ \t]*=[ \t]*\"|_VERSION[ \t]+\")")
string(REGEX MATCH "([0-9]+)\\.([0-9]+)\\.([0-9]+)" _suite_version
       "${_suite_version_line}")
if(NOT _suite_version)
  message(FATAL_ERROR "could not read the version from src/version.hpp")
endif()
project(repair_suite VERSION ${CMAKE_MATCH_1}.${CMAKE_MATCH_2}.${CMAKE_MATCH_3} LANGUAGES CXX)


set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()
include(GNUInstallDirs)

set(HEARTH_DSP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/third_party/hearth-dsp"
    CACHE PATH "Path to the hearth-dsp checkout")
if(NOT EXISTS "${HEARTH_DSP_DIR}/include/hdsp/hdsp.hpp")
  message(FATAL_ERROR "hearth-dsp not found at ${HEARTH_DSP_DIR}")
endif()
include_directories("${HEARTH_DSP_DIR}/include")

enable_testing()

set(CLAP_DIR "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_LIBDIR}/clap"
    CACHE PATH "Directory where CLAP bundles are installed")
set(LV2_DIR "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_LIBDIR}/lv2"
    CACHE PATH "Directory where the LV2 bundle is installed")

find_package(PkgConfig REQUIRED)
find_package(Threads REQUIRED)
pkg_check_modules(LV2 REQUIRED IMPORTED_TARGET lv2)
pkg_check_modules(CAIRO REQUIRED IMPORTED_TARGET cairo)
pkg_check_modules(FREETYPE REQUIRED IMPORTED_TARGET freetype2)
# The editor hosts are X11 on Linux (the CLAP editor is Cocoa on macOS), so
# X11 stays optional.  Linux CI can pass -DSUITE_NO_X11=ON to build the same
# subset that macOS builds.
option(SUITE_NO_X11 "Skip X11 editor targets (portable subset)" OFF)
if(APPLE OR SUITE_NO_X11)
  set(SUITE_X11 OFF)
else()
  pkg_check_modules(X11 REQUIRED IMPORTED_TARGET x11)
  set(SUITE_X11 ON)
endif()

set(REPAIR_UI_SOURCES src/ui/panel.cpp)

# ---------------------------------------------------------------------------
# CLAP plugin: one cairo editor (X11 on Linux, Cocoa on macOS).
# ---------------------------------------------------------------------------
set(REPAIR_RESOURCE_FILES
  "${CMAKE_SOURCE_DIR}/assets/fonts/Jost-ExtraBold.ttf"
  "${CMAKE_SOURCE_DIR}/assets/fonts/OFL.txt")

if(APPLE)
enable_language(OBJCXX)
add_library(repair_suite MODULE
  src/clap/repair_suite_clap.cpp
  ${REPAIR_UI_SOURCES}
  src/ui/cocoa_view.mm)
target_include_directories(repair_suite PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  "${CMAKE_SOURCE_DIR}/third_party/clap/include"
  ${CAIRO_INCLUDE_DIRS})
target_compile_definitions(repair_suite PRIVATE SUITE_MACOS_COCOA=1)
target_compile_options(repair_suite PRIVATE -fobjc-arc)
target_link_libraries(repair_suite PRIVATE
  PkgConfig::CAIRO PkgConfig::FREETYPE
  "-framework Cocoa" "-framework CoreGraphics" "-framework QuartzCore"
  Threads::Threads ${CMAKE_DL_LIBS})
target_compile_features(repair_suite PRIVATE cxx_std_17)
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  target_compile_options(repair_suite PRIVATE -Wall -Wextra -fvisibility=hidden)
endif()
set_target_properties(repair_suite PROPERTIES
  PREFIX ""
  OUTPUT_NAME "RepairSuite"
  SUFFIX ".dylib"
  LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/macos")

set(REPAIR_CLAP_BUNDLE "${CMAKE_BINARY_DIR}/clap/RepairSuite.clap")
find_program(DYLIBBUNDLER dylibbundler)
# Always recreated: a bundle left over from an earlier build can hide a
# changed executable or stale resources.
add_custom_target(repair_suite_bundle ALL
  COMMAND ${CMAKE_COMMAND} -E remove_directory "${REPAIR_CLAP_BUNDLE}"
  COMMAND ${CMAKE_COMMAND} -E make_directory
          "${REPAIR_CLAP_BUNDLE}/Contents/MacOS"
  COMMAND ${CMAKE_COMMAND} -E copy
          "$<TARGET_FILE:repair_suite>"
          "${REPAIR_CLAP_BUNDLE}/Contents/MacOS/RepairSuite"
  COMMAND ${CMAKE_COMMAND} -E copy
          "${CMAKE_SOURCE_DIR}/packaging/macos/Info.plist"
          "${REPAIR_CLAP_BUNDLE}/Contents/Info.plist"
  COMMAND ${CMAKE_COMMAND} -E make_directory
          "${REPAIR_CLAP_BUNDLE}/Contents/Resources/RepairSuite.resources"
  COMMAND ${CMAKE_COMMAND} -E copy_if_different ${REPAIR_RESOURCE_FILES}
          "${REPAIR_CLAP_BUNDLE}/Contents/Resources/RepairSuite.resources/"
  DEPENDS repair_suite ${REPAIR_RESOURCE_FILES})
if(DYLIBBUNDLER)
  add_custom_command(TARGET repair_suite_bundle POST_BUILD
    COMMAND "${DYLIBBUNDLER}" -od -b
            -x "${REPAIR_CLAP_BUNDLE}/Contents/MacOS/RepairSuite"
            -d "${REPAIR_CLAP_BUNDLE}/Contents/Frameworks"
            -p "@loader_path/../Frameworks")
endif()
# The bundle only exists after the build; create the path so the install
# rule is valid at configure time.
file(MAKE_DIRECTORY "${REPAIR_CLAP_BUNDLE}")
# ---------------------------------------------------------------------------
# VST3 and AUv2 projections of the same CLAP (clap-wrapper)
#
# Both wrappers load the .clap we just built from their own Contents/PlugIns,
# so the bundles stay self-contained: no copy of the plug-in has to be
# installed for the wrapper to work.
# ---------------------------------------------------------------------------
set(CLAP_WRAPPER_DOWNLOAD_DEPENDENCIES ON)
add_subdirectory(third_party/clap-wrapper EXCLUDE_FROM_ALL)

set(REPAIR_VST3_BUNDLE "${CMAKE_BINARY_DIR}/vst3/RepairSuite.vst3")
set(REPAIR_AUV2_BUNDLE "${CMAKE_BINARY_DIR}/au/RepairSuite.component")

add_library(repair_suite_vst3 MODULE)
add_dependencies(repair_suite_vst3 repair_suite_bundle)
target_add_vst3_wrapper(TARGET repair_suite_vst3
  OUTPUT_NAME "RepairSuite"
  BUNDLE_IDENTIFIER "com.tylorismusic.repairsuite"
  BUNDLE_VERSION "${PROJECT_VERSION}"
  ASSET_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/vst3"
  MACOS_EMBEDDED_CLAP_LOCATION "${REPAIR_CLAP_BUNDLE}")

add_library(repair_suite_auv2 MODULE)
add_dependencies(repair_suite_auv2 repair_suite_bundle)
target_add_auv2_wrapper(TARGET repair_suite_auv2
  OUTPUT_NAME "RepairSuite"
  BUNDLE_IDENTIFIER "com.tylorismusic.repairsuite"
  BUNDLE_VERSION "${PROJECT_VERSION}"
  MANUFACTURER_NAME "tylorismusic"
  MANUFACTURER_CODE "Tylr"
  SUBTYPE_CODE "RpSu"
  INSTRUMENT_TYPE "aufx"
  MACOS_EMBEDDED_CLAP_LOCATION "${REPAIR_CLAP_BUNDLE}")
# The AUv2 build helper loads the CLAP bundle to read its metadata, and
# clap-wrapper only orders it after the CLAP library -- not after our bundle
# target, whose POST_BUILD runs dylibbundler over the same bundle.  Without
# this the helper can dlopen a bundle that is being rewritten (SIGSEGV).
add_dependencies(repair_suite_auv2-build-helper repair_suite_bundle)
set_target_properties(repair_suite_auv2 PROPERTIES
  LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/au")

# The wrapper generates Contents/Info.plist with its AudioComponents entry at
# build time and copies it PRE_BUILD, but CMake writes its own default bundle
# plist when the wrapper links -- and only then.  A build where the CLAP
# changed but the wrapper did not relink kept whatever plist happened to be
# there, which is how a component ends up registered nowhere.  An always-run
# target installs the generated plist after every build; the signing targets
# depend on it, so the signature covers it.
add_custom_target(repair_suite_auv2_plist ALL
  COMMAND ${CMAKE_COMMAND} -E copy
          "${CMAKE_BINARY_DIR}/repair_suite_auv2-build-helper-output/auv2_Info.plist"
          "$<TARGET_BUNDLE_DIR:repair_suite_auv2>/Contents/Info.plist"
  COMMENT "Installing the generated AUv2 Info.plist"
  DEPENDS repair_suite_auv2)

# Embedding the CLAP happens PRE_BUILD, which invalidates any signature the
# wrapper had, so re-sign the finished bundles.
find_program(CODESIGN codesign)
if(CODESIGN)
  add_custom_target(repair_suite_vst3_sign ALL
    COMMAND "${CODESIGN}" --force --deep --sign - "${REPAIR_VST3_BUNDLE}"
    COMMENT "Ad-hoc signing ${REPAIR_VST3_BUNDLE}"
    DEPENDS repair_suite_vst3
    VERBATIM)
  add_custom_target(repair_suite_auv2_sign ALL
    COMMAND "${CODESIGN}" --force --deep --sign - "${REPAIR_AUV2_BUNDLE}"
    COMMENT "Ad-hoc signing ${REPAIR_AUV2_BUNDLE}"
    DEPENDS repair_suite_auv2
    VERBATIM)
  add_dependencies(repair_suite_auv2_sign repair_suite_auv2_plist)

# clap-wrapper embeds the CLAP and reads its metadata in PRE_BUILD steps, and
# add_dependencies only *orders* the build -- it does not re-link the wrapper
# when the CLAP changes.  A build that changed only the CLAP therefore kept the
# previously embedded copy: the .clap was new but the AU/VST3 still loaded the
# old plug-in (and reported the old version).  Touching a source that both
# wrappers compile forces a re-link, which re-runs the embed and the metadata
# helper.  The cost is one small compile and link per build.
file(WRITE "${CMAKE_BINARY_DIR}/wrapper_stamp.cpp" "// wrapper build stamp\n")
add_custom_target(repair_suite_wrapper_stamp ALL
  COMMAND ${CMAKE_COMMAND} -E touch "${CMAKE_BINARY_DIR}/wrapper_stamp.cpp"
  COMMENT "Stamping the wrapper rebuild")
foreach(_wrapper repair_suite_vst3 repair_suite_auv2)
  target_sources(${_wrapper} PRIVATE "${CMAKE_BINARY_DIR}/wrapper_stamp.cpp")
  add_dependencies(${_wrapper} repair_suite_wrapper_stamp)
endforeach()
endif()

install(DIRECTORY "${REPAIR_CLAP_BUNDLE}" DESTINATION "${CLAP_DIR}")
elseif(SUITE_X11)
add_library(repair_suite MODULE
  src/clap/repair_suite_clap.cpp
  ${REPAIR_UI_SOURCES})
target_include_directories(repair_suite PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  "${CMAKE_SOURCE_DIR}/third_party/clap/include")
target_link_libraries(repair_suite PRIVATE
  PkgConfig::CAIRO PkgConfig::FREETYPE PkgConfig::X11
  Threads::Threads ${CMAKE_DL_LIBS})
target_compile_features(repair_suite PRIVATE cxx_std_17)
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  target_compile_options(repair_suite PRIVATE -Wall -Wextra -fvisibility=hidden)
endif()
set_target_properties(repair_suite PROPERTIES
  PREFIX ""
  OUTPUT_NAME "RepairSuite"
  SUFFIX ".clap"
  LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/clap")

add_custom_target(repair_suite_bundle ALL
  COMMAND ${CMAKE_COMMAND} -E make_directory "${CMAKE_BINARY_DIR}/clap/RepairSuite.resources"
  COMMAND ${CMAKE_COMMAND} -E copy_if_different ${REPAIR_RESOURCE_FILES}
          "${CMAKE_BINARY_DIR}/clap/RepairSuite.resources/"
  DEPENDS repair_suite ${REPAIR_RESOURCE_FILES})

install(TARGETS repair_suite LIBRARY DESTINATION "${CLAP_DIR}")
install(FILES ${REPAIR_RESOURCE_FILES}
        DESTINATION "${CLAP_DIR}/RepairSuite.resources")
endif()  # APPLE / SUITE_X11

# ---------------------------------------------------------------------------
# LV2
# ---------------------------------------------------------------------------
set(LV2_BUNDLE_DIR "${CMAKE_BINARY_DIR}/lv2/repair-suite.lv2")

add_library(repair_suite_lv2 MODULE src/repair_suite_lv2.cpp)
target_include_directories(repair_suite_lv2 PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(repair_suite_lv2 PRIVATE PkgConfig::LV2)
target_compile_features(repair_suite_lv2 PRIVATE cxx_std_17)
set_target_properties(repair_suite_lv2 PROPERTIES
  PREFIX ""
  OUTPUT_NAME "repair_suite"
  LIBRARY_OUTPUT_DIRECTORY "${LV2_BUNDLE_DIR}")

if(SUITE_X11)
add_library(repair_suite_lv2_ui MODULE src/ui/lv2_ui.cpp ${REPAIR_UI_SOURCES})
target_include_directories(repair_suite_lv2_ui PRIVATE
  "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(repair_suite_lv2_ui PRIVATE
  PkgConfig::CAIRO PkgConfig::FREETYPE PkgConfig::X11
  PkgConfig::LV2 Threads::Threads)
target_compile_features(repair_suite_lv2_ui PRIVATE cxx_std_17)
set_target_properties(repair_suite_lv2_ui PROPERTIES
  PREFIX ""
  OUTPUT_NAME "repair_suite_ui"
  LIBRARY_OUTPUT_DIRECTORY "${LV2_BUNDLE_DIR}")
endif()  # SUITE_X11

add_custom_target(repair_suite_lv2_bundle ALL
  COMMAND ${CMAKE_COMMAND} -E make_directory "${LV2_BUNDLE_DIR}"
  COMMAND ${CMAKE_COMMAND} -E copy_if_different
          "${CMAKE_SOURCE_DIR}/lv2/manifest.ttl"
          "${CMAKE_SOURCE_DIR}/lv2/repair_suite.ttl"
          "${CMAKE_SOURCE_DIR}/lv2/presets.ttl"
          "${CMAKE_SOURCE_DIR}/assets/fonts/Jost-ExtraBold.ttf"
          "${CMAKE_SOURCE_DIR}/assets/fonts/OFL.txt"
          "${LV2_BUNDLE_DIR}/"
  DEPENDS repair_suite_lv2)
if(SUITE_X11)
  add_dependencies(repair_suite_lv2_bundle repair_suite_lv2_ui)
endif()

if(SUITE_X11)
add_custom_target(dist
  COMMAND ${CMAKE_COMMAND} -E make_directory "${CMAKE_BINARY_DIR}/dist"
  COMMAND ${CMAKE_COMMAND} -E tar czf
          "${CMAKE_BINARY_DIR}/dist/repair-suite-${PROJECT_VERSION}-linux-x86_64.tar.gz"
          lv2/repair-suite.lv2 clap/RepairSuite.clap clap/RepairSuite.resources
  WORKING_DIRECTORY "${CMAKE_BINARY_DIR}"
  DEPENDS repair_suite_lv2_bundle repair_suite_bundle
  COMMENT "Packing repair-suite-${PROJECT_VERSION}")
endif()  # SUITE_X11

install(TARGETS repair_suite_lv2 LIBRARY DESTINATION "${LV2_DIR}/repair-suite.lv2")
if(SUITE_X11)
  install(TARGETS repair_suite_lv2_ui
          LIBRARY DESTINATION "${LV2_DIR}/repair-suite.lv2")
endif()
install(FILES
  lv2/manifest.ttl
  lv2/repair_suite.ttl
  lv2/presets.ttl
  assets/fonts/Jost-ExtraBold.ttf
  assets/fonts/OFL.txt
  DESTINATION "${LV2_DIR}/repair-suite.lv2")

# ---------------------------------------------------------------------------
# Tests
# ---------------------------------------------------------------------------
add_executable(repair_engine_test test/test_engine.cpp)
target_include_directories(repair_engine_test PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_compile_features(repair_engine_test PRIVATE cxx_std_17)
add_test(NAME repair_engine COMMAND repair_engine_test)

add_executable(repair_panel_test test/test_panel.cpp ${REPAIR_UI_SOURCES})
target_include_directories(repair_panel_test PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(repair_panel_test PRIVATE PkgConfig::CAIRO PkgConfig::FREETYPE)
target_compile_features(repair_panel_test PRIVATE cxx_std_17)
add_test(NAME repair_panel COMMAND repair_panel_test)

add_executable(repair_ui_preview test/ui_preview.cpp ${REPAIR_UI_SOURCES})
target_include_directories(repair_ui_preview PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(repair_ui_preview PRIVATE PkgConfig::CAIRO PkgConfig::FREETYPE)
target_compile_features(repair_ui_preview PRIVATE cxx_std_17)

# ---------------------------------------------------------------------------
# Host load tests
# ---------------------------------------------------------------------------
pkg_check_modules(LILV QUIET IMPORTED_TARGET lilv-0)

if(APPLE OR SUITE_X11)
add_executable(repair_clap_host_test test/clap_host_test.cpp)
target_include_directories(repair_clap_host_test PRIVATE
  "${CMAKE_SOURCE_DIR}/src"
  "${CMAKE_SOURCE_DIR}/third_party/clap/include")
target_link_libraries(repair_clap_host_test PRIVATE ${CMAKE_DL_LIBS})
target_compile_features(repair_clap_host_test PRIVATE cxx_std_17)
add_dependencies(repair_clap_host_test repair_suite_bundle)
if(APPLE)
  # The macOS CLAP is a bundle; dlopen the executable inside Contents/MacOS.
  set(REPAIR_CLAP_TEST_MODULE
    "${REPAIR_CLAP_BUNDLE}/Contents/MacOS/RepairSuite")
else()
  set(REPAIR_CLAP_TEST_MODULE "${CMAKE_BINARY_DIR}/clap/RepairSuite.clap")
endif()
add_test(NAME repair_clap_host
  COMMAND repair_clap_host_test "${REPAIR_CLAP_TEST_MODULE}")
endif()  # APPLE / SUITE_X11

if(LILV_FOUND)
  add_executable(repair_lv2_host_test test/lv2_host_test.cpp)
  target_include_directories(repair_lv2_host_test PRIVATE
    "${CMAKE_SOURCE_DIR}/src" ${PKG_CONFIG_LV2_INCLUDE_DIRS})
  target_link_libraries(repair_lv2_host_test PRIVATE PkgConfig::LILV)
  target_compile_features(repair_lv2_host_test PRIVATE cxx_std_17)
  add_dependencies(repair_lv2_host_test repair_suite_lv2_bundle)
  add_test(NAME repair_lv2_host
    COMMAND repair_lv2_host_test "${LV2_BUNDLE_DIR}")

endif()

if(SUITE_X11)
find_program(XVFB_RUN xvfb-run)
add_executable(repair_clap_gui_host_test test/clap_gui_host_test.cpp)
target_include_directories(repair_clap_gui_host_test PRIVATE
  "${CMAKE_SOURCE_DIR}/third_party/clap/include")
target_link_libraries(repair_clap_gui_host_test PRIVATE
  PkgConfig::X11 ${CMAKE_DL_LIBS})
target_compile_features(repair_clap_gui_host_test PRIVATE cxx_std_17)
add_dependencies(repair_clap_gui_host_test repair_suite_bundle)
if(XVFB_RUN)
  add_test(NAME repair_clap_gui_host
    COMMAND "${XVFB_RUN}" -a -s "-screen 0 1600x1000x24"
      "$<TARGET_FILE:repair_clap_gui_host_test>"
      "${CMAKE_BINARY_DIR}/clap/RepairSuite.clap")
else()
  add_test(NAME repair_clap_gui_host
    COMMAND repair_clap_gui_host_test "${CMAKE_BINARY_DIR}/clap/RepairSuite.clap")
endif()

add_executable(repair_lv2_ui_host_test test/lv2_ui_host_test.cpp)
target_include_directories(repair_lv2_ui_host_test PRIVATE
  "${CMAKE_SOURCE_DIR}/src" ${PKG_CONFIG_LV2_INCLUDE_DIRS})
target_link_libraries(repair_lv2_ui_host_test PRIVATE
  PkgConfig::X11 ${CMAKE_DL_LIBS})
target_compile_features(repair_lv2_ui_host_test PRIVATE cxx_std_17)
add_dependencies(repair_lv2_ui_host_test repair_suite_lv2_bundle)
if(XVFB_RUN)
  add_test(NAME repair_lv2_ui_host
    COMMAND "${XVFB_RUN}" -a -s "-screen 0 1600x1000x24"
      "$<TARGET_FILE:repair_lv2_ui_host_test>"
      "${LV2_BUNDLE_DIR}/repair_suite_ui.so")
else()
  add_test(NAME repair_lv2_ui_host
    COMMAND repair_lv2_ui_host_test "${LV2_BUNDLE_DIR}/repair_suite_ui.so")
endif()
endif()  # SUITE_X11

add_executable(repair_ttl_gen tools/gen_ttl.cpp)
target_include_directories(repair_ttl_gen PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_compile_features(repair_ttl_gen PRIVATE cxx_std_17)

find_package(Python3 COMPONENTS Interpreter QUIET)
if(Python3_FOUND)
  add_test(NAME repair_ttl
    COMMAND ${Python3_EXECUTABLE} "${CMAKE_SOURCE_DIR}/tools/check_ttl.py"
            $<TARGET_FILE:repair_ttl_gen> "${CMAKE_SOURCE_DIR}")
  add_test(NAME repair_separate_help
    COMMAND ${Python3_EXECUTABLE} "${CMAKE_SOURCE_DIR}/tools/repair_separate.py"
            --help)
  execute_process(
    COMMAND ${Python3_EXECUTABLE} -c "import PySide6"
    RESULT_VARIABLE REPAIR_PYSIDE6_RESULT
    OUTPUT_QUIET ERROR_QUIET)
  if(REPAIR_PYSIDE6_RESULT EQUAL 0)
    add_test(NAME repair_stems_gui
      COMMAND ${Python3_EXECUTABLE}
              "${CMAKE_SOURCE_DIR}/tools/repair_stems_gui.py" --selftest)
    set_tests_properties(repair_stems_gui PROPERTIES
      ENVIRONMENT "QT_QPA_PLATFORM=offscreen")
  endif()
endif()

install(PROGRAMS tools/repair_separate.py DESTINATION bin
        RENAME repair-separate)
install(PROGRAMS tools/repair_stems_gui.py DESTINATION bin
        RENAME repair-stems)
configure_file(
  "${CMAKE_SOURCE_DIR}/packaging/repair-stems.desktop.in"
  "${CMAKE_BINARY_DIR}/repair-stems.desktop"
  @ONLY)
install(FILES "${CMAKE_BINARY_DIR}/repair-stems.desktop"
        DESTINATION share/applications)

target_compile_options(repair_engine_test PRIVATE -UNDEBUG)

target_compile_options(repair_panel_test PRIVATE -UNDEBUG)

if(APPLE OR SUITE_X11)
  target_compile_options(repair_clap_host_test PRIVATE -UNDEBUG)
endif()

if(LILV_FOUND)
  target_compile_options(repair_lv2_host_test PRIVATE -UNDEBUG)
endif()

if(SUITE_X11)
  target_compile_options(repair_clap_gui_host_test PRIVATE -UNDEBUG)

  target_compile_options(repair_lv2_ui_host_test PRIVATE -UNDEBUG)
endif()
