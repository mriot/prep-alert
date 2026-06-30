cmake_minimum_required(VERSION 4.0)
project(PrepAlert LANGUAGES CXX RC)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

add_library(${PROJECT_NAME} SHARED ${CMAKE_SOURCE_DIR}/src/Main.cpp)

set_target_properties(${PROJECT_NAME} PROPERTIES
        RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
)

file(GLOB_RECURSE SRC_FILES CONFIGURE_DEPENDS
        src/*.cpp
        src/*.h
)

set(THIRD_PARTY_SOURCES
        third-party/gw2re/Util/Validation.cpp
        third-party/gw2re/Game/PropContext.cpp
        third-party/gw2re/Game/Char/Character.cpp
        third-party/gw2re/Game/Char/ChCliContext.cpp
        third-party/gw2re/Game/Combat/CbCombatant.cpp
        third-party/imgui/imgui.cpp
        third-party/imgui/imgui_draw.cpp
        third-party/imgui/imgui_tables.cpp
        third-party/imgui/imgui_widgets.cpp
)

target_sources(${PROJECT_NAME} PRIVATE
        ${SRC_FILES}
        ${THIRD_PARTY_SOURCES}
        src/PrepAlert.rc
)

set_source_files_properties(src/PrepAlert.rc PROPERTIES
        OBJECT_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/maps.json"
)

target_include_directories(${PROJECT_NAME} PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
        ${CMAKE_CURRENT_SOURCE_DIR}/src
        ${CMAKE_CURRENT_SOURCE_DIR}/third-party
        ${CMAKE_CURRENT_SOURCE_DIR}/third-party/gw2re
)

if (MSVC)
    target_compile_options(${PROJECT_NAME} PRIVATE /W3 /MP)

    target_compile_options(${PROJECT_NAME} PRIVATE
            $<$<CONFIG:Release>:/GL>
    )

    target_link_options(${PROJECT_NAME} PRIVATE
            $<$<CONFIG:Release>:/LTCG /OPT:REF /OPT:ICF>
    )

    set_property(TARGET ${PROJECT_NAME} PROPERTY
            MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>"
    )
endif ()

if (WIN32)
    add_custom_target(generate_version ALL
            COMMAND cmd /C "${CMAKE_SOURCE_DIR}/version.bat"
            WORKING_DIRECTORY "${CMAKE_SOURCE_DIR}"
    )
    add_dependencies(${PROJECT_NAME} generate_version)

    add_custom_target(patch_map_data ALL
            COMMAND cmd /C "uv run ${CMAKE_SOURCE_DIR}/scripts/map_data_patcher/main.py $<$<CONFIG:Debug>:--debug>"
            WORKING_DIRECTORY "${CMAKE_SOURCE_DIR}"
    )
    add_dependencies(${PROJECT_NAME} patch_map_data)
endif ()

if (WIN32)
    add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
            COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "$<TARGET_FILE:${PROJECT_NAME}>"
            "C:/Guild Wars 2/addons/${PROJECT_NAME}.dll.update"
            COMMAND ${CMAKE_COMMAND} -E echo "Copied ${PROJECT_NAME} to Guild Wars 2 addons folder."
            VERBATIM
    )
endif ()
