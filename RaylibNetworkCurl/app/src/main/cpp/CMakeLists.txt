cmake_minimum_required(VERSION 3.22.1)
project("raylibnetworkcurl" C)

# --- Sanitizer options ---
option(ENABLE_HWASAN "Enable HWASan for memory error detection (arm64 only)" OFF)
option(ENABLE_ASAN "Enable ASan for memory error detection" OFF)
if(ENABLE_HWASAN)
    add_compile_options(-fsanitize=hwaddress -fno-omit-frame-pointer -g)
    add_link_options(-fsanitize=hwaddress)
elseif(ENABLE_ASAN)
    add_compile_options(-fsanitize=address -fno-omit-frame-pointer -g)
    add_link_options(-fsanitize=address)
endif()

# --- Paths ---
set(MOONBIT_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../moonbit)
set(NATIVE_APP_GLUE_DIR ${ANDROID_NDK}/sources/android/native_app_glue)

# --- Run moon check at configure time to refresh .mooncakes dependencies ---
find_program(MOON_EXECUTABLE moon REQUIRED)
execute_process(
    COMMAND ${MOON_EXECUTABLE} check --target native
    WORKING_DIRECTORY ${MOONBIT_DIR}
    RESULT_VARIABLE _MOON_CHECK_RC
)
if(_MOON_CHECK_RC)
    message(FATAL_ERROR "moon check failed (rc=${_MOON_CHECK_RC})")
endif()

# --- Step 1: Load raylib + raylib_moonbit from mooncakes ---
add_subdirectory(
    ${MOONBIT_DIR}/.mooncakes/tonyfettes/raylib
    ${CMAKE_CURRENT_BINARY_DIR}/raylib_moonbit
)

# --- Step 2: Run moon build and ensure C source is emitted ---
# Newer toolchains emit a host object (__moonbit_link_core__/<pkg>.o) instead of a .c file
# on direct-object hosts. When that happens, invoke `moonc link-core -target native` using the
# exact link-core command reported by `moon build --target native --dry-run` so Android NDK
# can cross-compile the generated C.
set(MOONBIT_GENERATED_C ${MOONBIT_DIR}/_build/native/debug/build/raylibnetworkcurl.c)
set(_MOONBIT_CODEGEN_SCRIPT ${CMAKE_CURRENT_BINARY_DIR}/moonbit_codegen.cmake)
file(WRITE "${_MOONBIT_CODEGEN_SCRIPT}" [=[
set(ENV{MOON_COMPRESSED_C} "0")
execute_process(
    COMMAND "${MOON_EXECUTABLE}" build --target native
    WORKING_DIRECTORY "${MOONBIT_DIR}"
    RESULT_VARIABLE _BUILD_RC
)
if(NOT _BUILD_RC EQUAL 0)
    message(FATAL_ERROR "moon build --target native failed (rc=${_BUILD_RC})")
endif()

execute_process(
    COMMAND "${MOON_EXECUTABLE}" build --target native --dry-run
    WORKING_DIRECTORY "${MOONBIT_DIR}"
    OUTPUT_VARIABLE _DRY_RUN_OUT
    RESULT_VARIABLE _DRY_RUN_RC
)
if(NOT _DRY_RUN_RC EQUAL 0)
    message(FATAL_ERROR "moon build --target native --dry-run failed (rc=${_DRY_RUN_RC})")
endif()

string(REPLACE "\r\n" "\n" _DRY_RUN_OUT "${_DRY_RUN_OUT}")
string(REPLACE ";" "__SEMI__" _DRY_RUN_OUT "${_DRY_RUN_OUT}")
string(REPLACE "\n" ";" _DRY_RUN_LINES "${_DRY_RUN_OUT}")

set(_LINK_CORE_LINE "")
foreach(_LINE IN LISTS _DRY_RUN_LINES)
    if(_LINE MATCHES "(^|[/\\\\])moonc(\\.exe)?['\"]? link-core ")
        string(REPLACE "__SEMI__" ";" _LINK_CORE_LINE "${_LINE}")
        break()
    endif()
endforeach()

if(_LINK_CORE_LINE STREQUAL "")
    message(FATAL_ERROR "Could not locate 'moonc link-core' command in moon build --dry-run output")
endif()

separate_arguments(_LINK_ARGS NATIVE_COMMAND "${_LINK_CORE_LINE}")
list(POP_FRONT _LINK_ARGS _MOONC_CMD)

get_filename_component(_MOON_BIN_DIR "${MOON_EXECUTABLE}" DIRECTORY)
find_program(_MOONC_EXE NAMES moonc HINTS "${_MOON_BIN_DIR}" "${MOON_HOME}/bin" REQUIRED)

set(_NEW_ARGS "")
set(_ORIG_OUTPUT "")
set(_EXPECT_OUT FALSE)
set(_EXPECT_TARGET FALSE)
foreach(_ARG IN LISTS _LINK_ARGS)
    string(REPLACE "$MOON_HOME" "${MOON_HOME}" _ARG "${_ARG}")
    if(_EXPECT_OUT)
        set(_ORIG_OUTPUT "${_ARG}")
        list(APPEND _NEW_ARGS "${OUTPUT_C}")
        set(_EXPECT_OUT FALSE)
    elseif(_EXPECT_TARGET)
        list(APPEND _NEW_ARGS "native")
        set(_EXPECT_TARGET FALSE)
    else()
        list(APPEND _NEW_ARGS "${_ARG}")
        if(_ARG STREQUAL "-o")
            set(_EXPECT_OUT TRUE)
        elseif(_ARG STREQUAL "-target")
            set(_EXPECT_TARGET TRUE)
        endif()
    endif()
endforeach()

if(NOT _ORIG_OUTPUT MATCHES "\\.c$")
    if(NOT IS_ABSOLUTE "${_ORIG_OUTPUT}")
        set(_ORIG_OUTPUT "${MOONBIT_DIR}/${_ORIG_OUTPUT}")
    endif()
    if(NOT EXISTS "${OUTPUT_C}" OR "${_ORIG_OUTPUT}" IS_NEWER_THAN "${OUTPUT_C}")
        execute_process(
            COMMAND "${_MOONC_EXE}" ${_NEW_ARGS}
            WORKING_DIRECTORY "${MOONBIT_DIR}"
            RESULT_VARIABLE _LINK_RC
        )
        if(NOT _LINK_RC EQUAL 0)
            message(FATAL_ERROR "moonc link-core failed to emit ${OUTPUT_C} (rc=${_LINK_RC})")
        endif()
    endif()
endif()

if(NOT EXISTS "${OUTPUT_C}")
    message(FATAL_ERROR "Expected generated C file was not created: ${OUTPUT_C}")
endif()
]=])

add_custom_target(moonbit_codegen ALL
    COMMAND ${CMAKE_COMMAND}
        -DMOON_EXECUTABLE=${MOON_EXECUTABLE}
        -DMOON_HOME=${RAYLIB_MOONBIT_MOON_HOME}
        -DMOONBIT_DIR=${MOONBIT_DIR}
        -DOUTPUT_C=${MOONBIT_GENERATED_C}
        -P ${_MOONBIT_CODEGEN_SCRIPT}
    WORKING_DIRECTORY ${MOONBIT_DIR}
    BYPRODUCTS ${MOONBIT_GENERATED_C}
    COMMENT "Compiling MoonBit to C"
)

# --- Step 3: Build MoonBit runtime (including core/async C stubs) in isolation ---
# Only MOON_HOME/include, no raylib paths, so raylib's external/dirent.h does not shadow system dirent.h.
file(GLOB MOONBIT_RUNTIME_SRCS
    "${RAYLIB_MOONBIT_MOON_HOME}/lib/runtime/*.c"
)
add_library(moonbit_runtime OBJECT ${MOONBIT_RUNTIME_SRCS})
target_include_directories(moonbit_runtime PRIVATE
    ${RAYLIB_MOONBIT_MOON_HOME}/include
)
target_compile_options(moonbit_runtime PRIVATE
    -fwrapv -fno-strict-aliasing -ffp-contract=off -Wno-unused-value
)
target_compile_definitions(moonbit_runtime PRIVATE
    MOONBIT_TRIAL_DELETION=1
)

# --- Step 4: Build game shared library ---
set_source_files_properties(${MOONBIT_GENERATED_C} PROPERTIES
    GENERATED TRUE
    COMPILE_OPTIONS "-fwrapv;-fno-strict-aliasing;-ffp-contract=off;-Wno-unused-value"
    COMPILE_DEFINITIONS "MOONBIT_TRIAL_DELETION=1"
)
add_library(raylibnetworkcurl SHARED
    ${MOONBIT_GENERATED_C}
    $<TARGET_OBJECTS:moonbit_runtime>
    # Android native app glue
    ${NATIVE_APP_GLUE_DIR}/android_native_app_glue.c
)
add_dependencies(raylibnetworkcurl moonbit_codegen)

target_include_directories(raylibnetworkcurl PRIVATE
    ${NATIVE_APP_GLUE_DIR}
)

target_compile_definitions(raylibnetworkcurl PUBLIC PLATFORM_ANDROID)
set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -u ANativeActivity_onCreate")

target_link_libraries(raylibnetworkcurl raylib_moonbit dl)

# --- Sanitizer: copy runtime .so into APK so the dynamic linker finds it ---
set(_CLANG_RT_DIR "${CMAKE_ANDROID_NDK}/toolchains/llvm/prebuilt/${ANDROID_HOST_TAG}/lib/clang/19/lib/linux")
if(ENABLE_HWASAN)
    set(_SAN_RT "${_CLANG_RT_DIR}/libclang_rt.hwasan-aarch64-android.so")
elseif(ENABLE_ASAN)
    set(_SAN_RT "${_CLANG_RT_DIR}/libclang_rt.asan-${CMAKE_ANDROID_ARCH_ABI_ALIAS}-android.so")
    # Map ABI to clang triple
    if(ANDROID_ABI STREQUAL "arm64-v8a")
        set(_SAN_RT "${_CLANG_RT_DIR}/libclang_rt.asan-aarch64-android.so")
    elseif(ANDROID_ABI STREQUAL "armeabi-v7a")
        set(_SAN_RT "${_CLANG_RT_DIR}/libclang_rt.asan-arm-android.so")
    elseif(ANDROID_ABI STREQUAL "x86_64")
        set(_SAN_RT "${_CLANG_RT_DIR}/libclang_rt.asan-x86_64-android.so")
    endif()
endif()
if(DEFINED _SAN_RT AND EXISTS "${_SAN_RT}")
    add_custom_command(TARGET raylibnetworkcurl POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${_SAN_RT}" "$<TARGET_FILE_DIR:raylibnetworkcurl>/"
        COMMENT "Bundling sanitizer runtime into APK"
    )
elseif(DEFINED _SAN_RT)
    message(WARNING "Sanitizer runtime not found at ${_SAN_RT}")
endif()
