#######################################################################
#  COPYRIGHT (C) 2026 SAMUEL ZORMEISTER, ALL RIGHTS RESERVED.
#
#  Redistribution and use in source and binary forms, with or without modification, 
#  are permitted provided that the following conditions are met:
#
#  1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
#
#  2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and 
#     the following disclaimer in the documentation and/or other materials provided with the distribution.
#
#  3. Neither the name of the copyright holder nor the names of its contributors may be used to 
#     endorse or promote products derived from this software without specific prior written permission.
#
#  THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS “AS IS” AND ANY EXPRESS OR IMPLIED WARRANTIES,
#  INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.
#  IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
#  (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
#  HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
#  ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
#######################################################################

cmake_minimum_required(VERSION 3.25)
project(protobuf LANGUAGES C CXX)

include(CheckIncludeFile)
include(CheckIncludeFileCXX)
include(CheckSymbolExists)
include(CheckLibraryExists)

# we're just going to assume that every modern compiler is sane.
set(HASH_MAP_H <unordered_map>)
set(HASH_MAP_CLASS unordered_map)
set(HASH_SET_H <unordered_set>)
set(HASH_SET_CLASS unordered_set)
set(HASH_NAMESPACE std)

check_include_file(dlfcn.h HAVE_DLFCN_H)
check_include_file(fcntl.h HAVE_FCNTL_H)
check_include_file(inttypes.h HAVE_INTTYPES_H)
check_include_file(limits.h HAVE_LIMITS_H)
check_include_file(memory.h HAVE_MEMORY_H)
check_include_file(stdint.h HAVE_STDINT_H)
check_include_file(stdlib.h HAVE_STDLIB_H)
check_include_file(string.h HAVE_STRING_H)
check_include_file(strings.h HAVE_STRINGS_H)
check_include_file(sys/stat.h HAVE_SYS_STAT_H)
check_include_file(sys/types.h HAVE_SYS_TYPES_H)
check_include_file(pthread.h HAVE_PTHREAD)
check_include_file(unistd.h HAVE_UNISTD_H)

set(STDC_HEADERS 1)

if (CMAKE_C_COMPILER_ID STREQUAL GNU OR CMAKE_C_COMPILER_ID STREQUAL Clang OR CMAKE_C_COMPILER_ID STREQUAL AppleClang)
set(_GNU_SOURCE 1)
endif()

set(PACKAGE protobuf)
set(PACKAGE_NAME "Protocol Buffers")
set(PACKAGE_TARNAME protobuf)
set(PACKAGE_VERSION 2.3.0)
set(PACKAGE_STRING "Protocol Buffers 2.3.0")
set(PACKAGE_BUGREPORT "protobuf@googlegroups.com")
set(VERSION 2.3.0)

check_include_file_cxx(${HASH_MAP_H} HAVE_HASH_MAP)
check_include_file_cxx(${HASH_SET_H} HAVE_HASH_SET)

if (NOT NERVE_THIRDPARTY_WE_HAVE_ZLIB_ALREADY)
check_library_exists(z deflate "" HAVE_ZLIB)
else()
set(HAVE_ZLIB 1)
endif()

check_symbol_exists(ftruncate unistd.h HAVE_FTRUNCATE)
check_symbol_exists(memset string.h HAVE_MEMSET)
check_symbol_exists(mkdir sys/stat.h HAVE_MKDIR)
check_symbol_exists(strchr string.h HAVE_STRCHR)
check_symbol_exists(strerror string.h HAVE_STRERROR)
check_symbol_exists(strtol stdlib.h HAVE_STRTOL)


configure_file(config.h.cmake.in config.h)

#
# [samuelfzormeister]: the STATIC library is to mirror what we need for Nerve.
#                      someone can fork this if they want.
#
add_library(protobuf STATIC 
    src/google/protobuf/stubs/common.cc
    src/google/protobuf/stubs/once.cc
    src/google/protobuf/stubs/hash.cc
    src/google/protobuf/extension_set.cc
    src/google/protobuf/generated_message_util.cc
    src/google/protobuf/message_lite.cc
    src/google/protobuf/repeated_field.cc
    src/google/protobuf/wire_format_lite.cc
    src/google/protobuf/io/coded_stream.cc
    src/google/protobuf/io/zero_copy_stream.cc
    src/google/protobuf/io/zero_copy_stream_impl_lite.cc
    src/google/protobuf/stubs/strutil.cc
    src/google/protobuf/stubs/substitute.cc
    src/google/protobuf/stubs/structurally_valid.cc
    src/google/protobuf/descriptor.cc
    src/google/protobuf/descriptor.pb.cc
    src/google/protobuf/descriptor_database.cc
    src/google/protobuf/dynamic_message.cc
    src/google/protobuf/extension_set_heavy.cc
    src/google/protobuf/generated_message_reflection.cc
    src/google/protobuf/message.cc
    src/google/protobuf/reflection_ops.cc
    src/google/protobuf/service.cc
    src/google/protobuf/text_format.cc
    src/google/protobuf/unknown_field_set.cc
    src/google/protobuf/wire_format.cc
    src/google/protobuf/io/gzip_stream.cc
    src/google/protobuf/io/printer.cc
    src/google/protobuf/io/tokenizer.cc
    src/google/protobuf/io/zero_copy_stream_impl.cc
    src/google/protobuf/compiler/importer.cc
    src/google/protobuf/compiler/parser.cc
)

add_library(protoc STATIC
    src/google/protobuf/compiler/code_generator.cc
    src/google/protobuf/compiler/command_line_interface.cc
    src/google/protobuf/compiler/plugin.cc
    src/google/protobuf/compiler/plugin.pb.cc
    src/google/protobuf/compiler/subprocess.cc
    src/google/protobuf/compiler/zip_writer.cc
    src/google/protobuf/compiler/cpp/cpp_enum.cc
    src/google/protobuf/compiler/cpp/cpp_enum_field.cc
    src/google/protobuf/compiler/cpp/cpp_extension.cc
    src/google/protobuf/compiler/cpp/cpp_field.cc
    src/google/protobuf/compiler/cpp/cpp_file.cc
    src/google/protobuf/compiler/cpp/cpp_generator.cc
    src/google/protobuf/compiler/cpp/cpp_helpers.cc
    src/google/protobuf/compiler/cpp/cpp_message.cc
    src/google/protobuf/compiler/cpp/cpp_message_field.cc
    src/google/protobuf/compiler/cpp/cpp_primitive_field.cc
    src/google/protobuf/compiler/cpp/cpp_service.cc
    src/google/protobuf/compiler/cpp/cpp_string_field.cc
    src/google/protobuf/compiler/java/java_enum.cc
    src/google/protobuf/compiler/java/java_enum_field.cc
    src/google/protobuf/compiler/java/java_extension.cc
    src/google/protobuf/compiler/java/java_field.cc
    src/google/protobuf/compiler/java/java_file.cc
    src/google/protobuf/compiler/java/java_generator.cc
    src/google/protobuf/compiler/java/java_helpers.cc
    src/google/protobuf/compiler/java/java_message.cc
    src/google/protobuf/compiler/java/java_message_field.cc
    src/google/protobuf/compiler/java/java_primitive_field.cc
    src/google/protobuf/compiler/java/java_service.cc
    src/google/protobuf/compiler/python/python_generator.cc
)

add_executable(protoc_exec src/google/protobuf/compiler/main.cc)

target_link_libraries(protoc_exec PRIVATE protobuf protoc)

if (NOT HAVE_ZLIB)
target_link_libraries(protoc_exec PRIVATE z)
endif()

set_target_properties(protoc_exec PROPERTIES OUTPUT_NAME protoc)

target_include_directories(protobuf PRIVATE 
    ${CMAKE_CURRENT_LIST_DIR}/src
)

target_include_directories(protoc PRIVATE 
    ${CMAKE_CURRENT_LIST_DIR}/src
)

target_include_directories(protoc_exec PRIVATE 
    ${CMAKE_CURRENT_LIST_DIR}/src
)

if (MSVC)
target_include_directories(protobuf PRIVATE 
    ${CMAKE_CURRENT_LIST_DIR}/vsprojects
)

target_include_directories(protoc PRIVATE 
    ${CMAKE_CURRENT_LIST_DIR}/vsprojects
)

target_include_directories(protoc_exec PRIVATE 
    ${CMAKE_CURRENT_LIST_DIR}/vsprojects
)
else()
target_include_directories(protobuf PRIVATE 
    ${CMAKE_CURRENT_BINARY_DIR}
)

target_include_directories(protoc PRIVATE 
    ${CMAKE_CURRENT_BINARY_DIR}
)

target_include_directories(protoc_exec PRIVATE 
    ${CMAKE_CURRENT_BINARY_DIR}
)
endif()

