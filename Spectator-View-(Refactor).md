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

## Example Unity Scene
Spectator View currently has one [example scene](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Examples/ExampleScene.unity). It may be worth compiling and running said scene before attempting to setup your own Spectator View experience.

## Setup
coming soon...

## Building
Spectator View contains a [PlatformSwitcherEditor](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Editor/PlatformSwitcherEditor.cs) Unity editor component that can assist in switching between platforms. Toggling platforms with said component should apply any needed build configuration settings as well as any platform specific capabilities.

![Spectator View Platform Switcher](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/spectatorViewPlatformSwitcher.png)

### HoloLens
After using the Platform Switcher to specify the HoloLens platform, Spectator View shouldn't require any additional customization when compared to other HoloLens projects. To generate a visual studio solution with Unity use File -> Build Settings -> Build. Then open the generated solution in visual studio, compile and deploy.

![Spectator View HoloLens Build Settings](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/spectatorViewHoloLensBuildSettings.png)

### iOS
details coming soon...
>Note: Building an iOS Spectator View experience will require a Mac and XCode.

### Android
Unlike iOS, an Android Spectator View experience can be compiled and deployed entirely from a PC. However, for Spectator View's android recording component to work, you will need to export the project from Unity and compile/deploy the experience with Android Studio. Unity did not have an obvious choice for Android screen capture when beginning the Android Spectator View experience. A custom activity, [ScreenRecorderActivity.java](https://github.com/Microsoft/MixedRealityToolkit-Unity/tree/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Plugins/Android), was created to bridge this feature gap.

![Spectator View Android Build Settings](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/spectatorViewAndroidBuildSettings.png)

After selecting the Android platform with the platform switcher component, open Unity's build settings. Select in the android build menu to 'Export Project'. Then press the 'Export' button. This will generate an android solution that can be opened, compiled and deployed in Android Studio. However, when building in Android Studio, make sure that your AndroidManifest.xml declares ScreenRecorderActivity as the primary activity compared to the default UnityPlayerActivity. Also ensure that android.permission.RECORD_AUDIO and android.permission.WRITE_EXTERNAL_STORAGE have been added to your AndroidManifest.xml

![Spectator View Android Studio Manifest](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/spectatorViewAndroidStudioManifest.png)

# Architecture
Spectator View logic lives in the MixedRealityToolkit.Extensions directory. Extensions are components that may be maintained by Microsoft or non-Microsoft MRTK community members. As an extension, usage of Spectator View should not require dependencies on the rest of the MRTK code base, but it should continue to remain compatible with MRTK projects.

## Key Components
Many of the key components defined in Spectator View are applicable to other shared experiences. A high level overview of component [interface definitions](https://github.com/Microsoft/MixedRealityToolkit-Unity/tree/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces) and their intended functionality are outlined below.

### [IMatchMakingService](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/IMatchMakingService.cs), [IPlayerService](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/IPlayerService.cs) and [INetworkingService](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/INetworkingService.cs)
**IMatchMakingService** - A match making service is responsible for connecting a single device to a shared app experience.

**IPlayerService** - A player service is responsible for providing information on what users exist, enter and leave a shared app experience.

**INetworkingService** - A networking service is responsible for sending data over a network between users.

### [ISpatialCoordinateService](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/ISpatialCoordinateService.cs)
**ISpatialCoordinateService** - A spatial coordinate service enables physically locating a user's device in an app experience. For spectator view, this is a shared app experience. 

### [IMarkerDetector](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/IMarkerDetector.cs) and [IMarkerVisual](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/IMarkerVisual.cs)
**IMarkerDetector** - A marker detector is a component capable of locating a marker (ArUco marker, etc) in a local application's 3D 
space.

**IMarkerVisual** - A marker visual is a component capable of showing a marker (ArUco marker, etc). For the default Spectator View experience, mobile devices display ArUco markers on their screen via the IMarkerVisual component.

### [IRecordingService](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/IRecordingService.cs) and [IRecordingServiceVisual](https://github.com/Microsoft/MixedRealityToolkit-Unity/tree/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces)

**IRecordingService** - A recording service is a component capable of recording screen content to a video file. Different platforms (HoloLens, iOS, Android, etc) have different recording service implementations.

**IRecordingServiceVisual** - A recording service visual is aware of IRecordingService functionality and is responsible for the UI/user interactions that kick off any recording logic. 

## High Level Overview
Majority of the Spectator View setup logic can be found in [SpectatorView.cs](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/SpectatorView.cs). Said script is responsible for the following setup process:
1. On Awake(), SpectatorView assesses that it has all of its needed service components. It also registers any service component observers.
2. On Start(), SpectatorView subscribes to any various service component events.
>Note: Subscriptions to service events as well as maintaining service observers is explicitly conducted in SpectatorView to prevent services from taking dependencies on one another. As a richer MRTK shared experience code base is defined and acceptable component dependencies are better understood, this may change.
3. On Update(), SpectatorView interacts with the IMatchMakingService to understand whether or not it has established any network connections with other devices. If no connection is found, it attempts to connect via the IMatchMakingService.
4. On Update(), after SpectatorView establishes a network connection, it begins interacting with the ISpatialCoordinateService to try and obtain the transform from its local app origin to the shared app experience origin. If a valid transform is found, its applied to the scene root GameObject. Applying this transform results in the local app content being positioned relative to the shared app experience origin, which effectively places holograms in the same physical location across devices.

### Setting up the connection
coming soon...

### Setting up shared spatial coordinates
coming soon...

### Customizing UI
coming soon...

# Debugging
coming soon...