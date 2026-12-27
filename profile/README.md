<p align="center"><img src="https://raw.githubusercontent.com/StackAnvil/.github/main/assets/logo.png" alt="StackAnvil anvil and spark logo" width="160"></p>

# StackAnvil

StackAnvil maintains experimental patches for Minecraft protocol projects. You can play on Bedrock servers from Java Edition with Fabric mods or ViaProxy.

## Play

[Choose a setup and check the supported versions](https://stackanvil.pistonmaster.net/releases/), then follow the [player guide](https://stackanvil.pistonmaster.net/getting-started/).
For Fabric, import the modpack or use the Bedrock add-on and ViaFabricPlus JARs from [the same release](https://github.com/StackAnvil/patches/releases/latest).

## Contribute

Start in [StackAnvil/patches](https://github.com/StackAnvil/patches) to change a patch or report a problem. Repositories ending in `-changestack` contain generated source histories. Use them to trace changes and submit edits to the patch that owns the code.

| Repository | What lives there |
| --- | --- |
| [patches](https://github.com/StackAnvil/patches) | The patch files, build tool, CI, and releases |
| [ViaBedrock](https://github.com/StackAnvil/ViaBedrock) | Fork branches for upstream ViaBedrock PRs |
| [viafabricplus-bedrock](https://github.com/StackAnvil/viafabricplus-bedrock) | Fork branches for Bedrock mod PRs |
| [CubeConverter](https://github.com/StackAnvil/CubeConverter) | Fork branches for model conversion PRs |
| [ViaProxy](https://github.com/StackAnvil/ViaProxy) | Fork branches for ViaProxy PRs |
| [ViaFabricPlus](https://github.com/StackAnvil/ViaFabricPlus) | Fork branches for ViaFabricPlus PRs. The client uses a pinned upstream build. |
| [maven](https://github.com/StackAnvil/maven) | Maven files for fully patched releases |
| [javadocs](https://github.com/StackAnvil/javadocs) | API reference for the latest fully patched release |

Developers can get release JARs from [StackAnvil Maven](https://stackanvil-maven.pistonmaster.net/) and browse the [Javadocs](https://stackanvil-jd.pistonmaster.net/). The [Maven and Javadocs guide](https://stackanvil.pistonmaster.net/libraries/) gives a Gradle example and direct links for each project.

The [contributing guide](https://stackanvil.pistonmaster.net/contributing/) explains how to report a problem or submit one feature patch.

StackAnvil is independent of the upstream projects. Its artifacts include experimental changes and are clearly marked `-StackAnvil`.
