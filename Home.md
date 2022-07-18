# Intro

Completely stock MoltenVK packages built using GitHub actions.

# Some archives have weird names?

If a release has a version appended with `-g` that’s the commit used.

If a release has a version appended with `-pr` that’s the currently open PR that the build was built from.

# Can these be used with CrossOver?

Yes, however additional modifications would then be required.

You’ll need to modify a bottles `cxbottle.conf`, for this to apply to newly generated bottles also you’ll need to modify `CrossOver.app/Contents/SharedSupport/CrossOver/share/crossover/bottle_data/cxbottle.conf`

Add the following;
```
MVK_ALLOW_METAL_FENCES=1
MVK_CONFIG_FULL_IMAGE_VIEW_SWIZZLE=1
MVK_CONFIG_RESUME_LOST_DEVICE=1
```

# Do these work with DXVK?

Yes, but _only_ versions that don’t require faked Vulkan extensions.