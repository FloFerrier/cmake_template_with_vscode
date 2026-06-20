FetchContent_Declare(
    unity
    GIT_REPOSITORY https://github.com/ThrowTheSwitch/Unity.git
    GIT_TAG v2.6.1
)
FetchContent_MakeAvailable(unity)

enable_testing()

include_directories(${unity_SOURCE_DIR/src})

add_executable(test_example)
target_sources(test_example PRIVATE test_main.c)
target_link_libraries(test_example unity)
add_test(NAME test_example COMMAND test_example)