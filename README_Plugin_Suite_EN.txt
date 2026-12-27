# STAL!N_UWU – grandMA3 Plugin Suite

**Community test build – feedback welcome**

This is an experimental plugin suite for grandMA3. It contains tools for creating moving-head effects, position presets, movement sequences and colour-picker layouts.

## Included plugins

- **Main Loader 1.1.2** – imports and starts the compatible plugins in this suite.
- **Effect Editor 1.6.9** – creates dimmer and moving-head effects and manages the moving-head group profiles used by VANPOS.
- **VANPOS Portable 2.4.0** – creates reference positions, static position presets and movement sequences with PhaserRecipe effects for moving-head groups. It also includes portable movement-definition export.
- **Colourpicker Builder 4.2.6.6** – creates colour-picker layouts, macros and presets.

## Requirements

- grandMA3 **2.5.1.1**.
- Fixtures must be patched in the show before you start.
- Create the required Moving Head groups in the show before running VANPOS. VANPOS uses the Moving Head groups selected in the Effect Editor.

## Installation and basic use

1. Copy this ZIP into grandMA3's `datapools/plugins` folder and extract it there. Keep the folder name `Plugins_by_STAL!N_UWU` unchanged.
2. If **Main Loader** is not already in your Plugin pool, import `Main_Loader_v112.xml` once.
3. Start **Main Loader**. It scans the suite folder and imports/starts the compatible plugins.
4. Use the Effect Editor to set up the Moving Head groups, then run VANPOS and follow its prompts to capture the five reference positions and build the position and movement layouts.

VANPOS uses the patched fixtures and the groups available in the current show. The generated presets, sequences and layouts are created in that show; the ZIP does not contain a fixture patch.

## Testing and feedback

This is a community test build and has not been validated on every showfile or console setup. Please share your grandMA3 version, a brief description of what you tested, any error messages, and the `PluginSuite.log` file if one was created.

Feedback, bug reports and suggestions are very welcome.
