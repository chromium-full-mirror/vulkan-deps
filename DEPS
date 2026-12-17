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
  'lunarg_vulkantools_revision': 'a0159d22f8dac172a1793728628cff71427b1163',

  # Current revision fo the SPIRV-Headers Vulkan support library.
  'spirv_headers_revision': 'ce4f29cd5a7b810166292fcf2bb0f7fb9918c60e',

  # Current revision of SPIRV-Tools for Vulkan.
  'spirv_tools_revision': '233e5476792e94b8db96db8e6680e3d543537e91',

  # Current revision of Khronos Vulkan-Headers.
  'vulkan_headers_revision': '27673755cc88467e5d201001df7152475275a97f',

  # Current revision of Khronos Vulkan-Loader.
  'vulkan_loader_revision': 'd5a0ccaa5f46c29c5d3260a85966e7895174bf26',

  # Current revision of Khronos Vulkan-Tools.
  'vulkan_tools_revision': '008f2def6a0a90327ca6f9df8f25d6e02f849f33',

  # Current revision of Khronos Vulkan-Utility-Libraries.
  'vulkan_utility_libraries_revision': '0e444b0ae29a920801d1eb5df1046a4932b96131',

  # Current revision of Khronos Vulkan-ValidationLayers.
  'vulkan_validation_revision': '0d7528138803364f0ad065b1f492edc329eef648',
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
