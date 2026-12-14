cmake_minimum_required(VERSION 3.20)
project(YMFMEngine VERSION 2.0.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_C_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_C_STANDARD_REQUIRED ON)

# -------------------------------------------------------
#  ymfm サブモジュールのパス
#  git submodule add https://github.com/madscient/ymfm-fix extern/ymfm
# -------------------------------------------------------
set(YMFM_DIR "${CMAKE_SOURCE_DIR}/extern/ymfm/src" CACHE PATH "ymfm src dir")

# =======================================================
#  ターゲット: YMFMEngine.dll / libYMFMEngine.so
# =======================================================
add_library(YMFMEngine SHARED
    src/FmEngineApi.cpp
    ${YMFM_DIR}/ymfm_opl.cpp
    ${YMFM_DIR}/ymfm_opn.cpp
    ${YMFM_DIR}/ymfm_opm.cpp
    ${YMFM_DIR}/ymfm_ssg.cpp
    ${YMFM_DIR}/ymfm_pcm.cpp
    ${YMFM_DIR}/ymfm_opz.cpp
    ${YMFM_DIR}/ymfm_misc.cpp
    ${YMFM_DIR}/ymfm_adpcm.cpp
)

target_include_directories(YMFMEngine PRIVATE
    src/
    ${YMFM_DIR}
)

target_compile_definitions(YMFMEngine PRIVATE FMENGINE_EXPORTS)

if (MSVC)
    set_target_properties(YMFMEngine PROPERTIES
        LINK_FLAGS               "/DEF:\"${CMAKE_SOURCE_DIR}/src/FmEngineApi.def\""
        RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
        ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib"
        PDB_OUTPUT_DIRECTORY     "${CMAKE_BINARY_DIR}/bin"
        DEBUG_POSTFIX            ""
    )
    target_compile_options(YMFMEngine PRIVATE
        /Oi /GL /W4 /utf-8
        /wd4100   # unreferenced formal parameter (ymfm 内)
        /wd4244   # narrowing conversion (ymfm 内)
        /wd4251   # dll-interface warning
    )
    target_link_options(YMFMEngine PRIVATE /LTCG)
    target_sources(YMFMEngine PRIVATE src/FmEngineApi.rc)
endif()

if (CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(YMFMEngine PRIVATE -O3 -Wall -Wextra -fvisibility=hidden)
endif()

# =======================================================
#  インストール規則
#  cmake --install build --prefix <dir>
# =======================================================
install(TARGETS YMFMEngine
    RUNTIME DESTINATION bin    # .dll
    LIBRARY DESTINATION lib    # .so
    ARCHIVE DESTINATION lib    # .lib (import library)
)
install(FILES src/FmEngineApi.h DESTINATION include)
