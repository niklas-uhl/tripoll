# Copyright 2021-2022 Lawrence Livermore National Security, LLC and other
# TriPoll Project Developers. See the top-level COPYRIGHT file for details.
#
# SPDX-License-Identifier: MIT

# katric branch: TriPoll as a header-only library for katric's competitor adapter (no executables, no RMAT generator).
# YGM's own CMake is not run: it downloads Boost from source and builds Arrow/Parquet and Boost.JSON, none of which
# TriPoll's code path (ygm::comm, ygm::container::map) uses. Instead this file pins YGM's sources by SHA and declares
# the INTERFACE target tripoll::ygm over its include directory, with only the dependencies that path needs: MPI,
# cereal (headers), spdlog (header-only), Boost (headers: unordered, container).
cmake_minimum_required(VERSION 3.24)

project(TriPoll VERSION 0.1 DESCRIPTION "Triangle Surveys with Metadata" LANGUAGES CXX)

include(FetchContent)

find_package(MPI REQUIRED)
find_package(Threads REQUIRED)
if(NOT TARGET Boost::headers)
  find_package(Boost 1.75 REQUIRED CONFIG)
endif()

# YGM master (v0.9 + hubcast), from the fork's katric branch: comm::reset() frees all buffers between counts while
# keeping the MPI communicators (katric resets before each count), and ~comm completes its cancelled receives.
# TriPoll's last update targeted YGM's develop branch of 2023-07, which no longer exists (squash-merged into v0.6);
# include/ carries the renames for the current API. SOURCE_SUBDIR points to a directory without a CMakeLists.txt, so
# FetchContent_MakeAvailable only downloads.
FetchContent_Declare(
  tripoll_ygm
  GIT_REPOSITORY https://github.com/niklas-uhl/ygm.git
  GIT_TAG 1ef7b654bc3782f5dc47e2b4b4e5e490b0ad9a01 # katric (on LLNL/ygm master 0072d87, 2026-08-31)
  SOURCE_SUBDIR no-cmake
  SYSTEM EXCLUDE_FROM_ALL)
# cereal (YGM's serialization), headers only
FetchContent_Declare(
  tripoll_cereal
  GIT_REPOSITORY https://github.com/USCiLab/cereal.git
  GIT_TAG ebef1e929807629befafbb2918ea1a08c7194554 # v1.3.2
  SOURCE_SUBDIR no-cmake
  SYSTEM EXCLUDE_FROM_ALL)
FetchContent_MakeAvailable(tripoll_ygm tripoll_cereal)

if(NOT TARGET spdlog::spdlog_header_only)
  FetchContent_Declare(
    spdlog
    GIT_REPOSITORY https://github.com/gabime/spdlog.git
    GIT_TAG 27cb4c76708608465c413f6d0e6b8d99a4d84302 # v1.14.1, as YGM
    SYSTEM EXCLUDE_FROM_ALL)
  FetchContent_MakeAvailable(spdlog)
endif()

add_library(tripoll_ygm INTERFACE)
add_library(tripoll::ygm ALIAS tripoll_ygm)
target_include_directories(tripoll_ygm SYSTEM INTERFACE ${tripoll_ygm_SOURCE_DIR}/include
                                                        ${tripoll_cereal_SOURCE_DIR}/include)
target_compile_features(tripoll_ygm INTERFACE cxx_std_20)
target_link_libraries(tripoll_ygm INTERFACE MPI::MPI_CXX Threads::Threads Boost::headers spdlog::spdlog_header_only)
if(UNIX AND NOT APPLE)
  target_link_libraries(tripoll_ygm INTERFACE rt)
endif()

add_library(tripoll INTERFACE)
add_library(tripoll::tripoll ALIAS tripoll)
target_include_directories(tripoll INTERFACE ${CMAKE_CURRENT_SOURCE_DIR}/include)
target_compile_features(tripoll INTERFACE cxx_std_20)
target_link_libraries(tripoll INTERFACE tripoll::ygm)
