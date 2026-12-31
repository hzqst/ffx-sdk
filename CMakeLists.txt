cmake_minimum_required(VERSION 3.10)

# ffx-sdk
# Provides the AMD FSR SDK (FidelityFX API) upscaler headers and the signed runtime DLLs.
#
# Targets:
#   FFX-Headers - INTERFACE library providing the FFX API and upscaler include paths
#
# Functions:
#   copy_ffx_upscaler_dlls(TARGET_NAME BACKEND...) - Copies the loader and upscaler DLLs of the backends
#                                                    (dx12, vk) next to the target binary
#   get_ffx_upscaler_dlls(OUT_VAR BACKEND...)      - Returns the full paths of the same DLLs, e.g. for install()
#
# Usage in any CMake project:
#   FetchContent_Declare(ffx-sdk
#       GIT_REPOSITORY https://github.com/hzqst/ffx-sdk.git
#       GIT_TAG        <commit>
#   )
#   FetchContent_MakeAvailable(ffx-sdk)
#
#   target_link_libraries(MyApp PRIVATE FFX-Headers)
#   copy_ffx_upscaler_dlls(MyApp dx12 vk)
#
# The DLLs are meant to be loaded at run time with LoadLibrary, so no import library is provided.

if(NOT WIN32 OR NOT CMAKE_SIZEOF_VOID_P EQUAL 8)
    message(FATAL_ERROR "ffx-sdk supports Windows x64 only (got ${CMAKE_SYSTEM_NAME}).")
endif()

set(FFX_SDK_VERSION "2.4.0" CACHE INTERNAL "AMD FSR SDK version")
set(FFX_BIN_DIR "${CMAKE_CURRENT_SOURCE_DIR}/Kits/FidelityFX/signedbin" CACHE INTERNAL "FFX runtime library directory")

# --- FFX-Headers: INTERFACE library for include paths ---
# The headers include each other by relative path, so the directory layout of the SDK must be kept.
add_library(FFX-Headers INTERFACE)
target_include_directories(FFX-Headers INTERFACE
    "${CMAKE_CURRENT_SOURCE_DIR}/Kits/FidelityFX/api/include"
    "${CMAKE_CURRENT_SOURCE_DIR}/Kits/FidelityFX/upscalers/include"
)

# --- get_ffx_upscaler_dlls(OUT_VAR BACKEND...) ---
function(get_ffx_upscaler_dlls OUT_VAR)
    set(_ffx_dlls)
    foreach(_ffx_backend IN LISTS ARGN)
        if(NOT _ffx_backend MATCHES "^(dx12|vk)$")
            message(FATAL_ERROR "Unknown FFX backend '${_ffx_backend}'. Expected dx12 or vk.")
        endif()
        list(APPEND _ffx_dlls
            "${FFX_BIN_DIR}/amd_fidelityfx_loader_${_ffx_backend}.dll"
            "${FFX_BIN_DIR}/amd_fidelityfx_upscaler_${_ffx_backend}.dll"
        )
    endforeach()
    set(${OUT_VAR} "${_ffx_dlls}" PARENT_SCOPE)
endfunction()

# --- copy_ffx_upscaler_dlls(TARGET_NAME BACKEND...) ---
function(copy_ffx_upscaler_dlls TARGET_NAME)
    get_ffx_upscaler_dlls(_ffx_dlls ${ARGN})
    if(NOT _ffx_dlls)
        return()
    endif()
    add_custom_command(TARGET ${TARGET_NAME} POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different ${_ffx_dlls} "$<TARGET_FILE_DIR:${TARGET_NAME}>"
        COMMENT "Copying FFX upscaler runtime for ${TARGET_NAME}"
        VERBATIM
    )
endfunction()
