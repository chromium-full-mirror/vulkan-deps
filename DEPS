# This file is used to manage Vulkan dependencies for several repos. It is
# used by gclient to determine what version of each dependency to check out, and
# where.

# Avoids the need for a custom root variable.
use_relative_paths = True
git_dependencies = 'SYNC'

vars = {
  'chromium_git': 'https://chromium.googlesource.com',

  # Current revision of glslang, the Khronos SPIRV compiler.
  'glslang_revision': '1464ad159135ddc44e9c0a398d29e29ef833061f',

  # Current revision of Lunarg VulkanTools
  'lunarg_vulkantools_revision': 'c51ab66e6e72623cc47f41ed77ac5d881c6409fe',

  # Current revision fo the SPIRV-Headers Vulkan support library.
  'spirv_headers_revision': '7944ae8122329d77f6618b5984bd95335828eb1a',

  # Current revision of SPIRV-Tools for Vulkan.
  'spirv_tools_revision': 'ad76d00a5cfe8591de539b85490b8b1fed1e48e9',

  # Current revision of Khronos Vulkan-Headers.
  'vulkan_headers_revision': '27673755cc88467e5d201001df7152475275a97f',

  # Current revision of Khronos Vulkan-Loader.
  'vulkan_loader_revision': '85adf3bc5b88235396bdd3f9c057d8aa83c9c7b6',

  # Current revision of Khronos Vulkan-Tools.
  'vulkan_tools_revision': '38b67334fdec800f76680d365c9dfc4595f1f78b',

  # Current revision of Khronos Vulkan-Utility-Libraries.
  'vulkan_utility_libraries_revision': '0e444b0ae29a920801d1eb5df1046a4932b96131',

  # Current revision of Khronos Vulkan-ValidationLayers.
  'vulkan_validation_revision': '1c525c1fc0199088a2cfca79f28715c0d2c5ada8',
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
