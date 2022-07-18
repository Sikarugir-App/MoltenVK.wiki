# Intro

Completely stock MoltenVK packages built using GitHub actions.

# Some archives have weird names?
If a release has a version appended with `-g` that’s the commit used.

If a release has a version appended with `-pr` that’s the currently open PR that the build was built from.

# Can these be used with CrossOver?
Yes.

You’ll need to overwrite the copy of libMoltenVK.dylib found at `CrossOver.app/Contents/SharedSupport/CrossOver/`

Additional modifications are required.

You’ll need to modify a bottles `cxbottle.conf`, for this to apply to newly generated bottles also you’ll need to modify `CrossOver.app/Contents/SharedSupport/CrossOver/share/crossover/bottle_data/cxbottle.conf`

Add the following;
```
MVK_ALLOW_METAL_FENCES=1
MVK_CONFIG_FULL_IMAGE_VIEW_SWIZZLE=1
MVK_CONFIG_RESUME_LOST_DEVICE=1
```
_Now also proceed to upgrade DXVK see the following section._

# Do these work with DXVK?
Yes, but _only_ versions that don’t require faked Vulkan extensions.

A good example of this is [DXVK-macOS](https://github.com/Gcenx/DXVK-macOS/releases/tag/v1.10.2)

# Can these be used with Winehq packages?
These are already being shipped in the latest Winehq 7.0 and later packages using the very latest version that’s available at that time.

## Warning
This isn't a drop-in replacement for CrossOver shipped MoltenVK, you will not receive support from CodeWeavers!

See [Custom DXVK and MoltenVK versions are not supported for CrossOver Mac](https://www.codeweavers.com/support/forums/general/?t=27;msg=257865#c1)