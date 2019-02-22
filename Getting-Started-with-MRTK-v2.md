# Welcome to the Mixed Reality Toolkit version 2!

This article will get you started using Mixed Reality Toolkit (MRTK) v2 and Unity to create mixed reality applications that run across multiple devices. It will also introduce you to many of the great features of the Mixed Reality Toolkit and how to configure it for your needs.

## Introduction

MRTK is an amazing open source toolkit that was first introduced when the Microsoft HoloLens was released, and would not be where it is today without the hard work of our developer community who have contributed to it. Over the past 3 years, we have listened to the feedback of our developer community, and built MRTK v2 to take the biggest concerns into account. 

MRTK v2 with Unity is an open source cross-platform development kit for mixed reality applications.  MRTK V2 is intended to accelerate development of applications targeting Microsoft HoloLens, Windows Mixed Reality immersive (VR) headsets and OpenVR. The project is aimed at reducing barriers to entry to create mixed reality applications and contribute back to the community as we all grow.

- [Minimum Requirements](#minimum-requirements)
- [Supported Devices](#supported-devices)
- [Features](#features)
- [Getting Started](#getting-started)

## Minimum Requirements

- [Unity](https://unity3d.com/get-unity/download) 2018.3.x or later
- [Microsoft Visual Studio 2017](https://visualstudio.microsoft.com) Community, Professional or Enterprise
- Windows SDK 10.0.17134 or later
- Windows 10 1803 or later

## Supported Devices

- Microsoft HoloLens
- Windows Mixed Reality immersive (VR) headsets
- OpenVR

## Features

- [Versioning](#versioning)
- [Modular Design](#modular-design)
- [Core](#core)
- [Platform Data Providers](#platform-data-providers)
- [System Services](#system-services)
- [Feature Packages](#feature-packages)

### Versioning

With the Beta 2 release of MRTK v2, we have changed our version numbering system to use [Semantic Versioning v2](https://semver.org). With this change, it will become clear from looking at the version number whether or not you can expect breaking changes to be contained. For example, when the major version changes from 2 to 3, you can expect that there is a high likelihood of API changes that may impact your application. We will provide migration guidance in the form of documentation and will strive to maintain source compatibility where possible, using the ObsoleteAttribute to indicate the new guidance.

### Modular Design

### Core

- [Definitions](#definitions)
- [Configuration Profile System](#configuration-profile-system)
- [Mixed Reality Toolkit Scene Object](#mixed-reality-toolkit-scene-object)
- [Unity Input Data Provider](#unity-input-data-provider)
- [Mixed Reality Toolkit Standard Shader](#mixed-reality-toolkit-standard-shader)

#### Definitions

Interface, class and data types for the Mixed Reality Toolkit are defined in the core. Systems, data providers and applications use these definitions to allow for easy support of multiple platforms without the need for writing a large amount of special case and duplicate code.

#### Configuration Profile System

The configuration profile system enables defining data provider and system service behaviors as assets that can be swapped at design and runtime.

#### Mixed Reality Toolkit Scene Object

The Mixed Reality Toolkit scene object is the central hub of MRTK v2. It is responsible for loading systems and providers and managing their lifetimes. Previously, the HoloToolkit required you to add in toolkit infrastructure components to your scenes that took attention away from your primary goal - creating and delivering a delightful experience.

Combined with the [profile system](#configuration-profile-system), the MixedRealityToolkit object adds the appropriate objects automatically at runtime using your configured settings. The scene hierarchy stays much less cluttered during development and you can focus your energies on what matters - your content.

#### Unity Input Data Provider

Support for joysticks, game controller, touch screens and mice is provided by the Unity Input data provider. This is a default provider in the core.

#### Mixed Reality Toolkit Standard Shader

The Mixed Reality Toolkit Standard Shader is a highly optimized shader that delivers beautiful results. Comparable to Unity's Standard Shader, the MRTK Standard Shader is ideally suited for mixed reality and mobile experiences and is the foundation of virtually all of the materials provided by MRTK.

### Platform Data Providers

- [Windows Mixed Reality](#windows-mixed-reality)
- [Windows Voice](#windows-voice)
- [OpenVR](#openvr)

#### Windows Mixed Reality

#### Windows Voice

#### OpenVR

### System Services

- [Boundary](#boundary)
- [Diagnostics](diagnostics)
- [Input](#input)
- [Spatial Awareness](#spatial-awareness)
- [Teleportation](#teleportation)

#### Boundary

The Mixed Reality Toolkit's Boundary System provides a visual indication of the user's virtual reality playspace within your applications. Boundary visualizations can help users stay comfortable and oriented in their experiences by providing visual indications of the real-world space.

#### Diagnostics

The Mixed Reality Toolkit's Diagnostics System enables in-application performance and diagnostic analysis that is updated based on where in the experience you are looking. The diagnostics system features a customized version of the [Visual Profiler](https://github.com/Microsoft/VisualProfiler-Unity).

#### Input

The Mixed Reality Toolkit's Input System delivers an action oriented approach that enables multiple controller types to have behaviors mapped to natural control layouts. It also provides support for enabling speech control in your applications.

#### Spatial Awareness

The Mixed Reality Toolkit's Spatial Awareness System enables applications to interact with surfaces in the user's world. From placing items on real-world surfaces to opening magic windows in walls, spatial awareness helps immerse users in your application.

#### Teleportation

The Mixed Reality Toolkit's Teleportation System enables users to comfortably move about virtual reality experiences by teleporting from place to place.

### Feature Packages

- [Audio](#audio)
- [Solvers](#solvers)
- [User Experience Controls](#user-experience-controls)
- [Standard Assets](#standard-assets)

#### Audio

#### Solvers

#### User Experience Controls

#### Standard Assets

## Getting Started

_coming soon_

## Conclusion

The Microsoft Mixed Reality Toolkit team is excited to welcome you to MRTK v2 and look forward to continuing to work with the community and to see what you build.
