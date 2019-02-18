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

Boundary visualizations are configured via the [Boundary Visualization Profile](#the-boundary-visualization-profile). Your application can opt to use the Mixed Reality Toolkit provided defaults (DefaultMixedRealityToolkitBoundaryVisualizationProfile.asset) or create a custom profile via the Assets > Create > Mixed Reality Toolkit > Mixed Reality Toolkit Boundary Visualization Profile menu item.

## The Boundary Visualization Profile

![Boundary Visualization Profile](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/boundaryVisualizationProfile.jpg)

*The Boundary Visualization Profile*

The Boundary Visualization Profile provides options for configuring:

* [General Settings](#general-settings)
* [Floor Settings](#floor-settngs)
* [Play Area Settings](#play-area-settings)
* [Tracked Area Settings](#tracked-area-settings)
* [Boundary Wall Settings](#boundary-wall-settings)
* [Boundary Ceiling Settings](#boundary-ceiling-settings)

Boundary visualizations are attached to the Mixed Reality Playspace object in the scene and teleport with the user.

### General Settings

![Boundary Visualization General Settings](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/boundarySystemGeneralSettings.jpg)

*Boundary Visualization General Settings*

#### Boundary Height

The boundary height indicates the distance above the floor plane at which the boundary ceiling should be rendered. The default value is 3 meters.

### Floor Settings

![Boundary Visualization Floor Settings](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/boundarySystemFloorSettings.jpg)

*Boundary Visualization Floor Settings*

#### Show

Indicates whether or not a floor plane is to be created and added to the scene. The default value is true.

#### Material

Indicates the material that should be used when creating the floor plane.

#### Scale

Indicates the size, in meters, of the floor plane to be created. The default scale is a 3 meter x 3 meter square.

#### Physics Layer

The layer on which the floor plane should be set. The default value is the Default layer.

### Play Area Settings

![Boundary Visualization Play Area Settings](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/boundarySystemPlayAreaSettings.jpg)

*Boundary Visualization Play Area Settings*

#### Show

Indicates whether or not a play area rectangle is be created and added to the scene. The default value is true.

#### Material

Indicates the material that should be used when creating the play area object.

#### Physics Layer

The layer on which the play area should be set. The default value is the Ignore Raycast layer.

### Tracked Area Settings

![Boundary Visualization Tracked Area Settings](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/boundarySystemTrackedAreaSettings.jpg)

*Boundary Visualization Tracked Area Settings*

#### Show

Indicates whether or not the outline of the tracked area is be created and added to the scene. The default value is true.

#### Material

Indicates the material that should be used when creating the tracked area outline.

#### Physics Layer

The layer on which the tracked area should be sets. The default value is the Ignore Raycast layer.

### Boundary Wall Settings

![Boundary Visualization Boundary Wall Settings](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/boundarySystemBoundaryWallSettings.jpg)

*Boundary Visualization Boundary Wall Settings*

#### Show

Indicates whether or not boundary wall planes are to be created and added to the scene. The default value is false.

#### Material

Indicates the material that should be used when creating the boundary wall planes.

#### Physics Layer

The layer on which the boundary walls should be set. The default value is the Ignore Raycast layer.

> Note: Setting the boundary wall component to a physics layer other than Ignore Raycast may prevent users from interacting with objects within the scene.

### Boundary Ceiling Settings

![Boundary Visualization Boundary Ceiling Settings](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/boundarySystemBoundaryCeilingSettings.jpg)

*Boundary Visualization Boundary Ceiling Settings*

#### Show

Indicates whether or not a boundary ceiling plane is to be created and added to the scene. The default value is false.

#### Material

Indicates the material that should be used when creating the boundary ceiling plane.

#### Physics Layer

The layer on which the boundary walls should be set. The default value is the Ignore Raycast layer.

> Note: Setting the boundary ceiling component to a physics layer other than Ignore Raycast may prevent users from interacting with objects within the scene.

## See Also

* Mixed Reality Toolkit Configuration Profile
* Implementing a Custom Boundary System
* [Experience Scales](https://docs.microsoft.com/en-us/windows/mixed-reality/coordinate-systems#mixed-reality-experience-scales) (docs.microsoft.com)


