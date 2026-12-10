# This file is used to manage Vulkan dependencies for several repos. It is
# used by gclient to determine what version of each dependency to check out, and
# where.

# Avoids the need for a custom root variable.
use_relative_paths = True
git_dependencies = 'SYNC'

vars = {
  'chromium_git': 'https://chromium.googlesource.com',

  # Current revision of glslang, the Khronos SPIRV compiler.
  'glslang_revision': 'bdf00b727b3a622573203bff0b6db503518905ad',

  # Current revision of Lunarg VulkanTools
  'lunarg_vulkantools_revision': 'a051b91595886a5735d257c2da229f8b025aa123',

  # Current revision of spirv-cross, the Khronos SPIRV cross compiler.
  'spirv_cross_revision': 'b8fcf307f1f347089e3c46eb4451d27f32ebc8d3',

  # Current revision fo the SPIRV-Headers Vulkan support library.
  'spirv_headers_revision': '7944ae8122329d77f6618b5984bd95335828eb1a',

  # Current revision of SPIRV-Tools for Vulkan.
  'spirv_tools_revision': '9c5bc9d91a93e80d07d5c175b2a69ebbe8d43db0',

  # Current revision of Khronos Vulkan-Headers.
  'vulkan_headers_revision': '69adb3b9f65bd88e3b1794dc04dd3a9de660f13b',

  # Current revision of Khronos Vulkan-Loader.
  'vulkan_loader_revision': 'bf7b4584ba10b662d1e45640313412a7dda7240e',

  # Current revision of Khronos Vulkan-Tools.
  'vulkan_tools_revision': 'f1598c17c9e3ad6375e03f44425281dac635df55',

  # Current revision of Khronos Vulkan-Utility-Libraries.
  'vulkan_utility_libraries_revision': 'b4017aa3e6fed086b9147825265bd9e5616e5148',

  # Current revision of Khronos Vulkan-ValidationLayers.
  'vulkan_validation_revision': '6f5ce56736ad99c182499aaca634509291ba5e63',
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
