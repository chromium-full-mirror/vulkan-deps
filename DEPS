# This file is used to manage Vulkan dependencies for several repos. It is
# used by gclient to determine what version of each dependency to check out, and
# where.

# Avoids the need for a custom root variable.
use_relative_paths = True
git_dependencies = 'SYNC'

vars = {
  'chromium_git': 'https://chromium.googlesource.com',

  # Current revision of glslang, the Khronos SPIRV compiler.
  'glslang_revision': '77380f9ed994c8b8da96e36f503841440a8daf29',

  # Current revision of Lunarg VulkanTools
  'lunarg_vulkantools_revision': 'b5e9669190623a3e635f38e1f7eaefdc0a6f3581',

  # Current revision fo the SPIRV-Headers Vulkan support library.
  'spirv_headers_revision': 'ce4f29cd5a7b810166292fcf2bb0f7fb9918c60e',

  # Current revision of SPIRV-Tools for Vulkan.
  'spirv_tools_revision': '3c0b4c87968853d17ed98f4d84ae1980177f769d',

  # Current revision of Khronos Vulkan-Headers.
  'vulkan_headers_revision': '27673755cc88467e5d201001df7152475275a97f',

  # Current revision of Khronos Vulkan-Loader.
  'vulkan_loader_revision': '85adf3bc5b88235396bdd3f9c057d8aa83c9c7b6',

  # Current revision of Khronos Vulkan-Tools.
  'vulkan_tools_revision': '38b67334fdec800f76680d365c9dfc4595f1f78b',

  # Current revision of Khronos Vulkan-Utility-Libraries.
  'vulkan_utility_libraries_revision': '0e444b0ae29a920801d1eb5df1046a4932b96131',

  # Current revision of Khronos Vulkan-ValidationLayers.
  'vulkan_validation_revision': 'a5872769400d0cfa91d54a6083a34ee5159c449c',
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
