# This file is used to manage Vulkan dependencies for several repos. It is
# used by gclient to determine what version of each dependency to check out, and
# where.

# Avoids the need for a custom root variable.
use_relative_paths = True
git_dependencies = 'SYNC'

vars = {
  'chromium_git': 'https://chromium.googlesource.com',

  # Current revision of glslang, the Khronos SPIRV compiler.
  'glslang_revision': 'd1af4663be4afac702c852479b233a93272165b9',

  # Current revision of Lunarg VulkanTools
  'lunarg_vulkantools_revision': '93927419ea9be0ea7fd6f9cf86373a7fd6d4dbd9',

  # Current revision of spirv-cross, the Khronos SPIRV cross compiler.
  'spirv_cross_revision': 'b8fcf307f1f347089e3c46eb4451d27f32ebc8d3',

  # Current revision fo the SPIRV-Headers Vulkan support library.
  'spirv_headers_revision': 'fb7d5ab23313c09950e95d55d88366a2ce6f40c6',

  # Current revision of SPIRV-Tools for Vulkan.
  'spirv_tools_revision': '4032a7e10e840871c64604f0cf81f499ea248ce1',

  # Current revision of Khronos Vulkan-Headers.
  'vulkan_headers_revision': 'ca4ece43971296ea761ab4d80425b2bdc142db71',

  # Current revision of Khronos Vulkan-Loader.
  'vulkan_loader_revision': '6e44707543b06978419e7e702f32aed9f6928b0f',

  # Current revision of Khronos Vulkan-Tools.
  'vulkan_tools_revision': '3013c784b9227d953e405510c176fe6145c01da4',

  # Current revision of Khronos Vulkan-Utility-Libraries.
  'vulkan_utility_libraries_revision': 'aefc25539c2546f67f1ec12c723d339e237e62a1',

  # Current revision of Khronos Vulkan-ValidationLayers.
  'vulkan_validation_revision': '16a0af0451783ff0443a4477339585e63eb97fa5',
}

deps = {
  'glslang/src': {
    'url': '{chromium_git}/external/github.com/KhronosGroup/glslang@{glslang_revision}',
  },

  'lunarg-vulkantools/src': {
    'url': '{chromium_git}/external/github.com/LunarG/VulkanTools@{lunarg_vulkantools_revision}',
  },

  'spirv-cross/src': {
    'url': '{chromium_git}/external/github.com/KhronosGroup/SPIRV-Cross@{spirv_cross_revision}',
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
