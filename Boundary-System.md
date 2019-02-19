# The Mixed Reality Toolkit Boundary System

The Mixed Reality Toolkit's Boundary System provides a visual indication of the user's virtual reality playspace within your applications. Boundary visualizations can help users stay comfortable and oriented in their experiences by providing visual indications of the real-world space.

## Boundary System Requirements

For boundaries to be detected and visualized, the following requirements must be met.

* The application is running on Virtual Reality hardware.
* The user has configured the platform's playspace boundary.
* The application has specified that it is designed for a room scale experience.

## Boundary System Components

The Mixed Reality Toolkit Boundary System can be configured to create several components. An application can utilize these components to help orient and/or inform the user of their position in the environment.

* [Floor](#floor)
* [Play Area](#play-area)
* [Tracked Area](#tracked-area)
* [Boundary Walls](#boundary-walls)
* [Boundary Ceiling](#boundary-ceiling)

### Floor

The floor component is a large, planar surface placed at and representing the real-world floor.

### Play Area

The play area component is the largest rectangular space within the tracked area.

### Tracked Area

The tracked area component represents the area outlined by the user when configuring the boundaries of their environment.

### Boundary Walls

The boundary walls component are vertical planar surfaces that align with the tracked area. Virtual reality platforms generally provide and automatic indication when a user is near the edge of the tracked area. The Mixed Reality Toolkit provides boundary walls to allow applications to provide custom visuals in addition to those provided by the platform.

### Boundary Ceiling

The boundary ceiling component is a planar surface containing the entire tracked area. It is placed above the user at a height configured by the application. The ceiling component can be used to help inform the user that there may be a physical object above them.

## Configuring the Boundary System

### Setting the Experience Scale

In order for the boundary system to successfully initialize, your application needs to indicate that it is designed for a room scale experience. The Target Scale value is set in the Mixed Reality Toolkit Configuration Profile's Experience Settings.

![Setting the Experience Scale](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/experienceScale.jpg)

*Setting the Experience Scale*

If the selected experience scale does not support boundaries a message will be displayed in the boundary settings section of the profile.

![Boundary Unavailable Message](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/boundariesUnavailableAlert.jpg)

*Boundary Unavailable Message*

### Setting Up the Boundary System

![Boundary System Settings](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/boundarySystemSettings.jpg)

*Boundary System Settings*

#### Enable Boundary System

For room scale applications, enabling the Boundary System will automatically request the configured boundary from the platform and create and render visuals to help the user feel comfortable and oriented within their space.

#### Boundary System Type

The Mixed Reality Toolkit provides application developers the ability to select the default Boundary System implementation (Microsoft.MixedReality.Toolkit.Services.BoundarySystem.MixedRealityBoundarySystem), a version from an installed extension or a custom implementation written by the developer.

![Boundary System Type Selection](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/boundarySystemTypeSelection.jpg)

*Boundary System Type Selection*

#### Boundary Visualization Profile

Boundary visualizations are configured via the [[Boundary Visualization Profile]]. Your application can opt to use the Mixed Reality Toolkit provided defaults (DefaultMixedRealityToolkitBoundaryVisualizationProfile.asset) or create a custom profile via the Assets > Create > Mixed Reality Toolkit > Mixed Reality Toolkit Boundary Visualization Profile menu item.

## See Also

* Mixed Reality Toolkit Profile
* [[Boundary Visualization Profile]]
* Implementing a Custom Boundary System
* Boundary Example
* [Experience Scales](https://docs.microsoft.com/en-us/windows/mixed-reality/coordinate-systems#mixed-reality-experience-scales) (docs.microsoft.com)


