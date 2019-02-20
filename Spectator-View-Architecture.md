# Architecture
Spectator View logic lives in the MixedRealityToolkit.Extensions directory. Extensions are components that may be maintained by Microsoft or non-Microsoft MRTK community members. As an extension, usage of Spectator View should not require dependencies on the rest of the MRTK code base, but it should continue to remain compatible with MRTK projects.

## Key Components
Many of the key components defined in Spectator View are applicable to other shared experiences. A high level overview of component [interface definitions](https://github.com/Microsoft/MixedRealityToolkit-Unity/tree/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces) and their intended functionality are outlined below.

### IMatchMakingService, IPlayerService and INetworkingService
* [**IMatchMakingService**](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/IMatchMakingService.cs) - A match making service is responsible for connecting a single device to a shared app experience.

* [**IPlayerService**](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/IPlayerService.cs)  - A player service is responsible for providing information on what users exist, enter and leave a shared app experience.

* [**INetworkingService**](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/INetworkingService.cs) - A networking service is responsible for sending data over a network between users.

### ISpatialCoordinateService
* [**ISpatialCoordinateService**](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/ISpatialCoordinateService.cs) - A spatial coordinate service enables physically locating a user's device in an app experience. For spectator view, this is a shared app experience. 

### IMarkerDetector and IMarkerVisual
* [**IMarkerDetector**](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/IMarkerDetector.cs)  - A marker detector is a component capable of locating a marker (ArUco marker, etc) in a local application's 3D 
space.

* [**IMarkerVisual**](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/IMarkerVisual.cs) - A marker visual is a component capable of showing a marker (ArUco marker, etc). For the default Spectator View experience, mobile devices display ArUco markers on their screen via the IMarkerVisual component.

### IRecordingService and IRecordingServiceVisual

* [**IRecordingService**](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces/IRecordingService.cs) - A recording service is a component capable of recording screen content to a video file. Different platforms (HoloLens, iOS, Android, etc) have different recording service implementations.

* [**IRecordingServiceVisual**](https://github.com/Microsoft/MixedRealityToolkit-Unity/tree/feature/spectatorView/Assets/MixedRealityToolkit.Extensions/SpectatorView/Scripts/Interfaces) - A recording service visual is aware of IRecordingService functionality and is responsible for the UI/user interactions that kick off any recording logic. 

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