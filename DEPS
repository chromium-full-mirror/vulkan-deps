# This file is used to manage Vulkan dependencies for several repos. It is
# used by gclient to determine what version of each dependency to check out, and
# where.

# Avoids the need for a custom root variable.
use_relative_paths = True
git_dependencies = 'SYNC'

vars = {
  'chromium_git': 'https://chromium.googlesource.com',

  # Current revision of glslang, the Khronos SPIRV compiler.
  'glslang_revision': '3bd74a3775e0a65710cbc2d40e9e5e1fc9046342',

  # Current revision of Lunarg VulkanTools
  'lunarg_vulkantools_revision': 'bdb6159d613374bebd6c7f62ace42697bebb7ef6',

  # Current revision fo the SPIRV-Headers Vulkan support library.
  'spirv_headers_revision': 'ce4f29cd5a7b810166292fcf2bb0f7fb9918c60e',

  # Current revision of SPIRV-Tools for Vulkan.
  'spirv_tools_revision': '97524272e2ed43bb8787f09c3101ea05f981f067',

  # Current revision of Khronos Vulkan-Headers.
  'vulkan_headers_revision': 'b32b336a4e540ca06c830c48deee337b6f5bca20',

  # Current revision of Khronos Vulkan-Loader.
  'vulkan_loader_revision': '624db06fcf3e47160a13aa9651601dc0f147c0dd',

  # Current revision of Khronos Vulkan-Tools.
  'vulkan_tools_revision': '9db22d2d1e35a9417e683ed30cef72f9b6ae2a78',

  # Current revision of Khronos Vulkan-Utility-Libraries.
  'vulkan_utility_libraries_revision': '3152ce4fde68276ce3fd650af2fb97efccc87ab5',

  # Current revision of Khronos Vulkan-ValidationLayers.
  'vulkan_validation_revision': '2f16d572f837b5572bad7ac8aaf403c6b21530f2',
}

deps = {
  'glslang/src': {
    'url': '{chromium_git}/external/github.com/KhronosGroup/glslang@{glslang_revision}',
  },

  'lunarg-vulkantools/src': {
    'url': '{chromium_git}/external/github.com/LunarG/VulkanTools@{lunarg_vulkantools_revision}',
  },

  'spirv-headers/src': {
    'url': '{chromium_git}/external/github.com/KhronosGroup/SPIRV-Headers@{spirv_headers_revision}',
  },

  'spirv-tools/src': {
    'url': '{chromium_git}/external/github.com/KhronosGroup/SPIRV-Tools@{spirv_tools_revision}',
  },

  'vulkan-headers/src': {
    'url': '{chromium_git}/external/github.com/KhronosGroup/Vulkan-Headers@{vulkan_headers_revision}',
  },

  'vulkan-loader/src': {
    'url': '{chromium_git}/external/github.com/KhronosGroup/Vulkan-Loader@{vulkan_loader_revision}',
  },

  'vulkan-tools/src': {
    'url': '{chromium_git}/external/github.com/KhronosGroup/Vulkan-Tools@{vulkan_tools_revision}',
  },

  'vulkan-utility-libraries/src': {
    'url': '{chromium_git}/external/github.com/KhronosGroup/Vulkan-Utility-Libraries@{vulkan_utility_libraries_revision}',
  },

  'vulkan-validation-layers/src': {
    'url': '{chromium_git}/external/github.com/KhronosGroup/Vulkan-ValidationLayers@{vulkan_validation_revision}',
  },
}
