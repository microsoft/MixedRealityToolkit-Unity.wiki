## Notes from 1/31/2018:

### **Uber shader update by Cameron and Josh:**
•	Mimics Unity’s standard shader but achieves 60 fps on HoloLens
•	UI look and feel is more like Holographic Shell and Fluent design techniques.
•	Cameron to help add this to the MRTK Shaders and make it awesome!
•	Goal is to easily share this shader out using NuGet even to other customers who may not need the full MRTK.
•	Cameron to add blending modes for more control for designers.

**### OpenXR cross VR design:**
•	Want to take a more drag and drop approach.
•	Hide complex details as much possible
o	Some folks prefer binaries but they cause grief for many developers. They want to see the code and play with it.
o	Can we use NuGet package based approach for pay for play features?
o	Unity’s new Scriptable objects are worth using here and investigating.
o	Dependency injection is not very conducive for rapid prototyping.
o	We want to support rapid prototyping with MRTK
•	Look at Unity’s latest Input system which is an open source project. They have implemented OpenXR standard.

### **Follow up on DocFx instead of Doxygen.**


***

## Notes from 1/24/2018:
### **Automated builds update:**
* Shared build agent with ready with internal service engineering (SE) team.
* @Josh will install required Unity via scripts for now until SE team does it for us.
* Internal SE team will eventually maintain Unity installs.
* @Josh successfully did a first trial run on that agent to determine issues.
* Unity Hub does not accept command line arguments hence it is challenging to use for this process.

### **Binary signing update:**
* @Kurtis and Neeraj have internal code signing permissions setup and going.
* @Kurtis has compiled and signed all binaries from the native MRTK.
* He also did some cleanup along with adding version numbers to native binaries.
* PR en route to update them in MRTK-Unity.
* Investigate: Can we add this to the automated process?
* Challenging since this is an older and ghetto way of signing things using a smart card etc.

### **Examples folder cleanup:**
* @Yoon is making headway and will ask for help from @Kurtis and @Neeraj.
* In editor description template / panel can it include URL to the README?
* @Yoon is also cleaning up old shaders and materials.
* Yet to address email feedback from Simon Jackson.
* Delete medical example and other non-working examples which are making load times crazy slow.
* Investigate: Can we look into better keyword search for finding examples/content on GitHub repo?

### **Namespace refactor update:**
* @Kurtis to update the binaries in @Simon’s namespace branch.
* @Kurtis to also update HoloToolkit.Sharing to MixedRealityToolkit.Sharing
* We need to test the namespace refactor branch. @Simon / @Kurtis to send out request when ready.
* New PR: Delete old shaders + obsolete classes.

### **Simple pointers and Multi-pointer update:**
* We need simple pointing and teleport rays based on several feedback pieces.
* @Neeraj / @Kurtis to add simple versions from MR250 (cleaned up)
* We need new input changes for pointing ray + teleport pointer which is taking much longer than we all anticipated.
* @Stephen and @Lars to update Raycast step stuff to make pointers work correctly.
* ETA for getting done is this week.

### **Merging strategy:**
1. First merge the Feature_NamespaceRefactor branch into development. @Jesse McCulloch do you think we request help from your known set of folks for testing and feedback along with us?
2. Second merge the Feature_Multipointers branch into development.

### **Topics for next week:**
* OpenXR based cross VR design discussion
* God shader update from Todd.

***
