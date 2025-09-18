if (NOT TARGET pico_button)
    add_library(pico_button INTERFACE)

    target_sources(pico_button INTERFACE
        ${CMAKE_CURRENT_LIST_DIR}/button.c
    )

    target_include_directories(pico_button INTERFACE
        ${CMAKE_CURRENT_LIST_DIR}
    )

    target_link_libraries(pico_button INTERFACE
        pico_stdlib
    )
endif()