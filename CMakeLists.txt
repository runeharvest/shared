INCLUDE_DIRECTORIES(${CMAKE_CURRENT_SOURCE_DIR})


IF(WITH_RYZOM_TOOLS OR WITH_RYZOM_SERVER)
ADD_SUBDIRECTORY(server_share)
ADD_SUBDIRECTORY(ai_share)
ADD_SUBDIRECTORY(game_share)
ENDIF()

IF(WITH_RYZOM_CLIENT)
  ADD_SUBDIRECTORY(game_share)
ENDIF()


IF(WITH_RYZOM_SERVER)
  ADD_SUBDIRECTORY(gameplay_module_lib)
ENDIF()

find_package(Protobuf CONFIG REQUIRED)
find_package(gRPC CONFIG REQUIRED)


set(PROTOC_EXE $<TARGET_FILE:protobuf::protoc>)
set(GRPC_CPP_PLUGIN_EXE $<TARGET_FILE:grpc_cpp_plugin>)

set(PROTO_ROOT ${CMAKE_SOURCE_DIR}/shared/proto)
file(GLOB_RECURSE ALL_PROTOS "${PROTO_ROOT}/*.proto")


set(GENERATED_SRCS "")
set(GENERATED_HDRS "")
set(GENERATED_GRPC_SRCS "")
foreach(proto_file IN LISTS ALL_PROTOS)
  file(RELATIVE_PATH proto_rel_path "${PROTO_ROOT}" "${proto_file}")
  get_filename_component(proto_rel_dir ${proto_rel_path} DIRECTORY)
  get_filename_component(name ${proto_file} NAME_WE)

  list(APPEND GENERATED_SRCS "${CMAKE_BINARY_DIR}/generated/${proto_rel_dir}/${name}.pb.cc")
  list(APPEND GENERATED_GRPC_SRCS "${CMAKE_BINARY_DIR}/generated/${proto_rel_dir}/${name}.grpc.pb.cc")
  list(APPEND GENERATED_HDRS "${CMAKE_BINARY_DIR}/generated/${proto_rel_dir}/${name}.pb.h")
  list(APPEND GENERATED_HDRS "${CMAKE_BINARY_DIR}/generated/${proto_rel_dir}/${name}.grpc.pb.h")
endforeach()

set(ALL_GEN_FILES ${GENERATED_SRCS} ${GENERATED_GRPC_SRCS} ${GENERATED_HDRS})

set(GEN ${CMAKE_BINARY_DIR}/generated)

add_custom_command(
  OUTPUT ${ALL_GEN_FILES}
  COMMAND ${CMAKE_COMMAND} -E make_directory ${GEN}
  COMMAND ${PROTOC_EXE}
          --proto_path=${PROTO_ROOT}
          --proto_path=${Protobuf_INCLUDE_DIRS}
          --proto_path=${Protobuf_PROTOC_INCLUDE_DIR}
          --cpp_out=${GEN}
          --grpc_out=${GEN}
          --plugin=protoc-gen-grpc=${GRPC_CPP_PLUGIN_EXE}
          ${ALL_PROTOS}
  DEPENDS ${ALL_PROTOS})

add_custom_target(protos ALL DEPENDS ${ALL_GEN_FILES})

add_library(api_msg STATIC ${GENERATED_SRCS})
add_dependencies(api_msg protos)
target_include_directories(api_msg PUBLIC ${GEN})
target_link_libraries(api_msg PUBLIC protobuf::libprotobuf)

add_library(api_grpc STATIC ${GENERATED_GRPC_SRCS})
add_dependencies(api_grpc protos)
target_include_directories(api_grpc PUBLIC ${GEN})
target_link_libraries(api_grpc PUBLIC api_msg grpc++)
