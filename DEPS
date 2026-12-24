# This file is used to manage Vulkan dependencies for several repos. It is
# used by gclient to determine what version of each dependency to check out, and
# where.

# Avoids the need for a custom root variable.
use_relative_paths = True
git_dependencies = 'SYNC'

vars = {
  'chromium_git': 'https://chromium.googlesource.com',

  # Current revision of glslang, the Khronos SPIRV compiler.
  'glslang_revision': '9ca251cdc6cc97f1e464eae7f2a5bf152ca0bcb6',

  # Current revision of Lunarg VulkanTools
  'lunarg_vulkantools_revision': 'bdb6159d613374bebd6c7f62ace42697bebb7ef6',

  # Current revision fo the SPIRV-Headers Vulkan support library.
  'spirv_headers_revision': 'ce4f29cd5a7b810166292fcf2bb0f7fb9918c60e',

  # Current revision of SPIRV-Tools for Vulkan.
  'spirv_tools_revision': '8d1dab26c05c1074957935926f234ebc7f70c0f2',

  # Current revision of Khronos Vulkan-Headers.
  'vulkan_headers_revision': 'b32b336a4e540ca06c830c48deee337b6f5bca20',

  # Current revision of Khronos Vulkan-Loader.
  'vulkan_loader_revision': 'b56f13ff99988510f25a1a902ad24b78baee49cf',

  # Current revision of Khronos Vulkan-Tools.
  'vulkan_tools_revision': '4eb1dfe850835bfef494592cea78b4c2da700ef9',

  # Current revision of Khronos Vulkan-Utility-Libraries.
  'vulkan_utility_libraries_revision': 'eae39c3f058eca50fcb69cc7aa53e59c547d82e5',

  # Current revision of Khronos Vulkan-ValidationLayers.
  'vulkan_validation_revision': 'c8802012eb67e459b24297759e02686b82f5cbd5',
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
