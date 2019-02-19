# Refactor
Spectator View is currently undergoing a major refactor to consolidate the [Spectator View (Preview)](https://github.com/Microsoft/MixedRealityToolkit-Unity/tree/htk_development/Assets/HoloToolkit-Preview/SpectatorView) and [Spectator View Pro](https://github.com/Microsoft/MixedRealityCompanionKit/tree/master/SpectatorView) code bases.

### Motivations
1) We want both the Spectator View (Preview), mobile experience, and Spectator View Pro, DSLR experience, to be based on the same code base. This should provide a more consistent developer story for shared experiences based on secondary view points and hopefully prove easier to maintain long term.
2) UNet, which has acted as Spectator View (Preview)'s networking component, has been [deprecated](https://blogs.unity3d.com/2018/08/02/evolving-multiplayer-games-beyond-unet/). So, we are building a new networking experience that is decoupled from the bulk of the spectator view logic. The intention is that any external developer can quickly customize or write their own networking stack as needed.
3) We want clearer abstractions for different components related to the Spectator View shared experience (Match making, sending data over a network, setting up a shared spatial coordinate system, etc.).
3) We want to support multiple spectator view experiences on the same network.
4) We want to enable the Spectator View experience on Android devices.

### Branches
To view the current state of the Spectator View Refactor, see the following feature branches:

1. Unity Logic - [Microsoft/MixedRealityToolkit-Unity:feature/spectatorView](https://github.com/Microsoft/MixedRealityToolkit-Unity/tree/feature/spectatorView)
2. Native Plugins - [Microsoft/MixedRealityToolkit:feature/spectatorView](https://github.com/Microsoft/MixedRealityToolkit/tree/feature/spectatorView)

# Usage

### Example Unity Scene
Spectator View currently has one [example scene](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Examples/ExampleScene.unity). It may be worth compiling and running said scene before attempting to setup your own Spectator View experience.

### Setup
coming soon...

### Building
Spectator View contains a [PlatformSwitcherEditor](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Editor/PlatformSwitcherEditor.cs) Unity editor component that can assist in switching between platforms. Toggling platforms with said component should apply any needed build configuration settings as well as any platform specific capabilities.

#### HoloLens

#### iOS
coming soon...

#### Android

# Architecture
Spectator View logic lives in the MixedRealityToolkit.Extensions directory. Extensions are components that may be maintained by Microsoft or non-Microsoft MRTK community members. As an extension, usage of Spectator View should not require dependencies on the rest of the MRTK code base, but it should continue to remain compatible with MRTK projects.

### Key Components
coming soon...

### Scenario Overview
coming soon...


# Debugging
coming soon...