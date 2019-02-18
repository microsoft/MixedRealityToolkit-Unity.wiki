# Using the Mixed Reality Toolkit Boundary System

The Mixed Reality Toolkit's Boundary System provides a visual indication of the user's virtual reality playspace within your applications. Boundary visualizations can help users stay comfortable and oriented in their experiences by providing visual indications of the real-world space.

## Boundary System Requirements

For boundaries to be detected and visualized, the following requirements must be met.

* The application is running on Virtual Reality hardware.
* The user has configured the platform's playspace boundary.
* The application has specified that it is designed for a room scale experience.

## Configuring the Boundary System

### Setting the Experience Scale

In order for the boundary system to successfully initialize, your application needs to indicate that it is designed for a room scale experience. The Target Scale value is set in the Mixed Reality Toolkit Configuration Profile's Experience Settings.

![Setting the Experience Scale](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/experienceScale.jpg)

*Setting the Experience Scale*

### Setting Up the Boundary System

![Boundary System Settings](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/boundarySystemSettings.jpg)

*Boundary System Settings*

#### Enable Boundary System

For room scale applications, enabling the Boundary System will automatically request the configured boundary from the platform and create and render visuals to help the user feel comfortable and oriented within their space.

#### Selecting the Boundary System Type

The Mixed Reality Toolkit provides application developers the ability to select the default Boundary System implementation (Microsoft.MixedReality.Toolkit.Services.BoundarySystem.MixedRealityBoundarySystem), a version from an installed extension or a custom implementation written by the developer.

![Boundary System Type Selection](https://github.com/Microsoft/MixedRealityToolkit-Unity/blob/wikiFiles/Documentation/images/boundarySystemTypeSelection.jpg)

*Boundary System Type Selection*

#### Specifying the Boundary Visualization Profile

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

### General Settings

<< >>

#### Boundary Height

<< >>

### Floor Settings

<< >>

#### Show

<< >>

#### Material

<< >>

#### scale

<< >>

#### Physics Layer

<< >>

### Play Area Settings

<< >>

#### Show

<< >>

#### Material

<< >>

#### Physics Layer

<< >>

### Tracked Area Settings

<< >>

#### Show

<< >>

#### Material

<< >>

#### Physics Layer

<< >>

### Boundary Wall Settings

<< >>

#### Show

<< >>

#### Material

<< >>

#### Physics Layer

<< >>

### Boundary Ceiling Settings

<< >>

#### Show

<< >>

#### Material

<< >>

#### Physics Layer

<< >>

## See Also

* Mixed Reality Toolkit Configuration Profile
* Implementing a Custom Boundary System
* [Experience Scales](https://docs.microsoft.com/en-us/windows/mixed-reality/coordinate-systems#mixed-reality-experience-scales) (external link)


