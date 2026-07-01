cmake_minimum_required(VERSION 4.2.1)



project(CmbstEngine)

#set(CMAKE_GENERATOR Ninja)
find_package(Vulkan REQUIRED)
find_package(Doxygen REQUIRED)
set(CMAKE_CXX_STANDARD 17)

#     set(CMAKE_C_COMPILER "c:/msys64/ucrt64/bin/gcc.exe")
#     set(CMAKE_CXX_COMPILER "c:/msys64/ucrt64/bin/gcc.exe")

set(SRC
      src/main.cpp
      src/first_app.cpp
      src/cmbst_window.cpp
      src/cmbst_pipeline.cpp
      src/cmbst_device.cpp
      src/cmbst_model.cpp
      src/cmbst_swap_chain.cpp
      src/cmbst_renderer.cpp
      src/simple_render_system.cpp
)



add_executable(${PROJECT_NAME} ${SRC})

add_subdirectory(ext/glfw-3.4)
#add_library(myInclude include)
#add_subdirectory(ext/VulkanSDK)

target_include_directories(${PROJECT_NAME}
      PUBLIC
      ${PROJECT_SOURCE_DIR}/ext/glfw-3.4.bin.MACOS/include
#OldVersion      ${PROJECT_SOURCE_DIR}/ext/VulkanSDK/1.4.335.0/Include
      ${PROJECT_SOURCE_DIR}/include
      ${PROJECT_SOURCE_DIR}/shaders
      ${PROJECT_SOURCE_DIR}/ext/VulkanSDK/1.4.350.1/macOS/include
)

target_link_libraries(${PROJECT_NAME}
      PRIVATE
      Vulkan::Vulkan
#NotMacOSMach-o file      ${CMAKE_CURRENT_SOURCE_DIR}/ext/glfw-3.4/build/src/Debug/glfw3.lib
      ${CMAKE_CURRENT_SOURCE_DIR}/ext/glfw-3.4.bin.MACOS/lib-arm64/libglfw.3.dylib
)
