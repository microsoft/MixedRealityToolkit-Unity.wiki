## Notes from 5/23/2018:
### Sprint 4
* Create branches when vNext is running
### May release
* First RC this week
* Target final release 5/25-29
### Schedule for locking Dev_Working_Branch
#### When to lock? Now
* Repository admins retain the ability to merge changes
* No new changes will be approved (outside of those already submitted)
* Suggest (Dave and Kurtis will do) side by side diff of May release and dev branch to ensure nothing gets lost.
### Top of Mind
#### Virtual / Override SDK class methods (For those who wish to extend existing classes)
* Potential perf issues
* Consider making copy of source file / rename class and make changes
* How to support possible precompiled MRTK release?
#### Future distribution thoughts
* NuGet - Compiled assemblies and prefabs
* Unity Asset Store
    * MRTK (Precompiled and prefabs)
    * MRTK Code (not compiled)
    * MRTK_Examples (not compiled)
* GitHub
    * MRTK (Precompiled and prefabs)
    * MRTK_Examples (not compiled)
    * Source zip/tar-gz files
    * Cloning repository


## Notes from 5/16/2018:
### Sprint 3
* Complete
### Sprint 4
* Starts today, runs until 5/30
### May release
* Release candidate Friday (5/18)?
* Version will be 2017.4.0.0
### Proposal: Remove Unity project structure from repository
* https://www.rageagainstthepixel.com/expert-import-mrtk/
* Keeping issue (#2082) open to collect community feedback and input
### Proposal: Maintain Unity release centric servicing branches
* Branches would be created when Unity declares LTS version
* Examples:
    * HoloToolkit_Unity2017_LTS
    * MixedRealityToolkit_Unity2018_LTS
* Will revisit when Unity 2018 reaches LTS
    * What should we do for .1, .2, etc. if the LTS release includes breaking changes?
### Top of Mind
#### Async building and Device Portal
* May need to back port to HTK 
* Unity 2018 support in HTK? Will try to support until vNext releases (support not guaranteed)
#### Double keyboard
* Investigate API check for newer Windows releases (Fall Creators and April 2018 updates)
#### Starting to populate June release with issues that will not make May release


## Notes from 5/9/2018:
No meeting. Members attending //build.


## Notes from 5/2/2018:

### Sprint 2 
* Complete
* Some tasks moved to Sprint 3
* Custom assembly issue -- Stephen to update shiproom with tracking id
### Sprint 3
* This sprint will not result in MVP / Alpha candidate
* Focus is on Input Manager and Interactions
### May 2018 release update
* Target week of 5/21 for release
* Discussion about version number
2017.4.0.0 - Sort of aligned with Unity LTS releases, 1805.0.0.0 - we like this, but the major version is lower than current releases, 201805.0.0.0 - similar to 1805.0.0.0, but feels too verbose
* We can handle script updates using #if UNITY_2017_4_OR_NEWER.
* We may need to provide guidance re: shaders and older Unity releases (there were changes in Unity 2017.3)
#### Release priorities
* Bug fixes
* Documentation updates
* UX Controls (ex: Dialogs and Progress indicators)
* SpectatorView (iOS - HoloLens)
### Top of Mind
#### When do we think we will hit vNext MVP/Alpha?
* Plan is to create release_MRTK, dev_MRTK (ongoing dev) and Alpha (stabilization) branches on 6/1
* //build occurs during Sprints 3 & 4, we are willing to slip as needed to release a true MVP
#### MVP / Alpha needs
* [Sprint 4] Boundaries
* [Sprint 4] Spatial Mapping, including Spatial Mapping Manager (to allow future support of other spatial data formats)
* [Sprint 3] Input Manager
* [Sprint 3] Interactions (sub-feature of Input Manager)
* [Done] Headset definitions
* [Done with caveats] Controller definitions
Should we make a custom assembly to work around issues we are hitting in Unity? Should be fixed in 2018.2. We can remove our workaround once there is a fix.
* [Done] Event Manager
#### MVP / Alpha use cases
* Be an actor in the scene
* Teleport / locomotion control
* Interact with objects (grasp, move, etc)
* Pointer (indicate intent)
* Spatial Mapping on HoloLens
* Boundaries on Immersive devices
#### vNext philosophy
Chain components together to create behaviors rather than writing (monolithic) code
#### Kat suggests a periodic "How to contribute to MRTK" AltSpace session
* All agree this is a good thing
* Suggested topics include: Best practices, coding guidelines, calls for help (ex: documentation localization, etc)
* Planned structure is 30 min presentation of how to get started, 30 min of Q&A
* Cadence? 6-8 weeks
* Consider a Mixer / Twitch broadcast


## Notes from 4/25/2018:

### Sprint 2 progress
* Simon will close his build tool PR, Stephen will submit his change instead
* Dave will file vNext PR for Spatial Mapping Layer
Consider a prompt and making it customizable.
### May 2018 release update
* Theme: UX Controls
### Top of Mind
#### Changes going into master branch
* We currently have three branches with three different namespaces
HoloToolkit.Unity (master), MixedRealityToolkit (Dev_Working_Branch), Microsoft.MixedReality.Toolkit (vNext)
#### vNext Alpha branch plan
* Branch vNext -> release_MRTK
* Delete vNext
* Branch release_MRTK -> dev_MRTK
Feature work to occur in dev_MRTK, stabilization branches (ex: Alpha) will be created as needed
* Dev_Working_Branch to be locked when release_MRTK is created
Will effectively become read-only / reference branch
#### Future branch structure
* Current / vNext Alpha
default branch == master
* vNext v1 release
default branch == release_MRTK
master becomes HoloToolkit_SustainedEngineering


## Notes from 4/18/2018:

### Sprint 1
* Complete!
* See https://github.com/Microsoft/MixedRealityToolkit-Unity/issues/1903 for details of what was done.
### Sprint 2
* Runs from 4/18 through 5/1
* https://github.com/Microsoft/MixedRealityToolkit-Unity/issues/1977 captures what is planned
### April 2018 release (2017.2.1.4)
* Signed off!
* Seven bugs found / fixed post RC release
* https://github.com/Microsoft/MixedRealityToolkit-Unity/releases/tag/2017.2.1.4
### Top of mind
#### Unity 5.6 support?
* Starting with the May 2018 release, Unity 5.6 will no longer be formally tested (2017.2.1.2 and .3 had "fails to build" bugs that went unnoticed)
* Official sign-of testing will be performed on Unity 2017.2 and Unity 2017.4
* Team remains open to fixing issues that impact users of Unity 5.6.x as they are filed
#### Runtime asserts
* Prefer wrapper assert/other debug methods to encapsulate functionality.
* Should we start also using .net (System.Diagnostics) debug features to enable runtime asserts/etc?
#### MRTK Instrumentation
* Investigating adding build-time, developer component usage data
* Data would help MRTK team better support community
* Goal would be an extensible framework that developers could leverage


## Notes from 4/11/2018:

### Sprint 1 Status
### MRTK v2017.2.1.4
* Releasing 4/16-18
* Based on master branch
* Pre-release packages (sourced from Patch4_Dev) to be published on GitHub 4/11-12
### MRTK May 2018 release
* Bug fixes
* Remaining UX elements from Dev_Working_Branch back ported to master
#### Investigating basing on Unity 2017.4.x
* Concert regarding breaking backwards compat (to 5.6.x)
* Editor changes can be handled with conditional compile blocks
* Shader property changes may be what stops us from moving to 2017.4.x for development
* Unity does a good job updating scripts to new APIs, so building our packages on 2017.2.1p2 is not a huge issue
### Top of Mind
#### vNext back compat?
* Want vNext clients on latest
* Baseline is 2018.x
* Need to decide how to handle TECH vs LTS Unity releases and compat.
### Dave needs to be faster updating the wiki shiproom notes!!
### Telemetry and metrics
#### Desire to better understand how the MRTK is being used
* For vNext, investigate Unity 2018.x's new analytics features
* !! Update documentation with what is being collected, how to opt in/out.
* MRTK Build window can provide UI to enable / disable telemetry logging
* MRTK project config window can set the default telemetry option
* !! If testing vNext during development, telemetry is opted in (this helps improve the development of the MRTK)
* !! Releases, including the Alpha, will allow for explicit opt in/out
* How can we extend / share telemetry data with app devs? ex: api heat maps. Consider logging both to Unity 2018's system and optionally back to MRTK team.


## Notes from 4/4/2018:

### vNext Sprint 1 starts today
* Ends 4/17
### Docs publishing update
* [Dave] Prototyping docs.microsoft.com option. 
* Likely file copies, link fixups, etc.
* Staging site next week
### Top of Mind
#### vNext SDK folder structure too flat?
- MixedRealityToolkit < - mostly pure C# Required
    - < Feature > < - optional folders
- MixedRealityToolkit-SDK < - optional, Monobehaviors, prefabs
    - < Feature > < - optional folders
### Sprint 1
#### https://github.com/Microsoft/MixedRealityToolkit-Unity/issues/1903
* Namespaces
* DAL: Controller / headset definitions
* Mixed Reality Manager
* Unity 2018.x support
* Port core input system
* Create core event manager (input system and others to build upon)
* Documentation guidelines doc
* Coding Standards updates


## Notes from 3/28/2018:

### Current state/stability of the Dev branch
### Propose taking namespace change in May / June release from master branch
#### Prepares users for the larger vNext changes
#### Ease cherry-picking from Dev for key fixes/features in future releases from master
* [Stephen] could cause confusion with vnext. Old projects are not expected to work.
* **Agree to keep old namespace.**
### Propose adopting a Unity style roadmap for master and vNext releases
#### Track features being worked on and which release (master) / sprint (vNext) the work is targeting
#### Update each feature with Red / Yellow / Green status (two week cadence to match sprint timing?)
* Using project pages is awesome.
* [Stephen] Can we add a page in MS docs that point to ours? (Dave will take on the question with Matt). 
* Follow the same pattern as MS docs.
### Officially starting vNext work
* [Stephen] suggest RS4 min for vNext, target MinViableProd around the OTA. HoloLens specifically.
* [Jaime] What about immersive devices (RS3)?
#### Schedule first sprint tasks / features / owners
* [Kat] Wed's sprints (first starts 4/4 ends 4/17)
* Self assign tasks based on available time
* [Jay] Project pages are better for external communication
#### Track on project pages
#### New Unity Input System
* Target for release 2018.2
##### Does this remove the need for our input manager? Does it simplify what we need to deliver?
* Setting SDK system up to be able to use a different input system.
* Do we still need an input manager?Input manager as an abstraction layer
### Back compat
* [Stephen] keep back compat in master. vNext removing back compat.
* [Dave] What about vNext and back compat? Always latest?
* [Josh] Building system to test packages on various versions of Unity. Will share with us.


## Notes from 3/21/2018:

### Release agility
#### How to best deliver new features independent of Unity releases
* Proposed version scheme for vNext: <min Unity>.<mrtk Year>.<mrtk Month>.<mrtk revision> (ex: 2018103.2018.05.2) - SemVer (https://semver.org/)?
* Release cadence for vNext - two week sprints
### Branch management
* Bringing oft requested features to today’s customers.
### vNext folder structure
* How will customers easily identify the features they do not need to import?Always have a core package. Could mirror Unity's 2018 package manager. We could also have the full package.
### Accelerating vNext
#### Define the minimum viable product
* Simon: WMR and OpenVR
* Lars: WMR first.
* Stephen: Support WMR (immersive and hololens), most of this exists in Dev. Needs input overhaul. Need to move to new structure and layering. Update documentation / style.
* What would we NOT ship without?Input, Interaction systems. Device layer. "Mixed Reality Manager" (equivalent of SDK manager in VRTK) - want to move away from singleton pattern, eliminate interdependencies. 80% perf increase.
* Prioritize interaction features.
#### What needs rewriting vs what should be ported (namespace change, folder structure, etc)
* Input, Interaction [post MVP WorldAnchors, SpatialMapping]
* Everything else, largely port / documentation / layering / coding style.
#### Integrating changes from master during vNext bring up.
### Coding style guide
* Feedback from customers that coding style guidelines are not always clear.
* Adopt a style-cop type tool that can be used pre-PR / maintain consistency?Internal vs SDK layer guidelines?


## Notes from 3/14/2018:

### Shipping pre-vNext updates from Dev_Working_Branch
#### Status: Created Patch4_Dev branch to take fixes into master
* Customers are asking for bounding box, arcing pointer, etc
* Namespace from Dev would be a breaking change
* Kurtis: If we do a full release, we should merge dev into master
#### Cherry-picking from Dev_Working_Branch -> Patch4_Dev
* Namespace will need to be reverted to HoloToolkit.Unity[.<>]
* Lars: Pointer changes requiring Input changes to work. If we cherry-pick, we break the ability to change system based on the needs of the feature.
* Jesse: Can we branch master into "intermediate", merge in Dev and release from there for folks who need new features. Be VERY explicit that this will entail breaking changes.
* Kurtis: Just want to release what we have in dev for customers!Agreed.
* Lars: Talk to Simon re: cleanup

### vNext
* Folder structure: Defer until more members are present
* Can we accelerate? What needs rewriting?: Defer until more members are present.


## Notes from 3/7/2018:

### Release process mechanics
#### Status: Approved
* For new unitypackages, create an issue and attach the package. Two members (excluding the package creator) need to download, install and test before it is released.
We should investigate automating as much of this process as possible, including release notes.. All agreed that getting extra eyes on releases is a good thing.

### Why was Sharing with UNET moved to Examples?
#### Status: Good with this, provided it gets documented.
The folder had components with dependencies to example resources. UNET is pretty well documented by Unity, this folder was mostly an example.

### **OpenXR cross VR design:** Branch management
Consider renaming master to legacy and using this for bug fixes. Dev_Working_Branch will remain parented to master.
Propose renaming vNext branch to Release and creating a Development branch off of it. Release would become the "new master".
We all liked the idea of squashing merges from Stabilization, though that would mean we need to delete / recreate once the merge occurs as to avoid history issues due to sharing the branch.

### **OpenXR cross VR design:** Documentation proposal
#### Status: Approved
* Simple, how-to documentation
    * Meaning and usage of public fields, including any “magic” values and if the value is required or optional (tooltip and documentation)
    * Usability
* Detailed API documentation
    * All public properties, methods, events, fields
    * Auto generated from source comments, should include version introduced.
PRs can be blocked due to lack of documentation
* Design / authoring documentation
    * Any special considerations for models, shaders, etc.
* Architecture documentation
    * Document proposed architecture. When approved, start coding. Design changes get reviewed and approved before being accepted.
* Breaking changes
    * Keep history
    * Document each area's breaking changes in the feature folder's BreakingChanges.md, roll up via links in root.

Investigating using GitHub pages for documentation. Potentially use a youtube channel for video content hosting with a static png and link in the doc pages.

### **OpenXR cross VR design:** Timeline
Today is March 7. By //build, we should have an preview release supporting Windows Mixed Reality and OpenVR. By end of June, Windows Mixed Reality and OpenVR will be v1 with a preview of another SDK.


## Notes from 2/18/2018:

### **OpenXR cross VR design:** Acceptance / improvement of the proposed folder structure
#### Status: Approved
* Ensure that we can flight new technologies in the MRTK. New architecture looks better for that but wants to make sure we do not paint ourselves into a corner.

### **OpenXR cross VR design:** Editor code (folders or assemblies, plus how will we manage / maintain them)
#### Status: Keep AS-IS (Editor folder in each feature folder)
Proposal: One editor folder with subfolders per area (mimic core feature structure)
* Custom assemblies are likely going to be needed sooner than later due to size of MRTK.
* If a user pulls the asset pack, how do they know what to include or not include.
* There are two types of editor components: Custom inspectors and editor only feature extensibility.

### **OpenXR cross VR design:** Should we change the root folder structure?
#### Status: Keep AS-IS (Structure as a Unity project)
* We will continue to provide Assets and ProjectSettings folders.

### LA Hackathon on 3/12-14
* Kat: There is a hackathon on 3/12-14 in LA. Can we come up with a way to package new toolkit features (bounding box, multiple pointers) for attendee use?
* We prefer not to distribute an untested release.
* Can we give the hackathon attendees something that they can use?
* Jaime: Recommend staying with the released MRTK. As needed, work with teams requiring the new features by directing them to the Dev_Working_Branch code or other toolkits.
* Neeraj: Consider creating prereleases/betas with new features while we undertake the longer vNext cycle.
* Prereleases/betas will be provided as Unity packages, not just tags in the dev branch.
* Kat: Will collect feedback via event surveys. Dave: Ask which version (release vs beta) was used for the project.

### Stephen is working on an Xbox controller plugin
* Uses Windows.Gaming.Input namespace.
* There are multiple different namespaces for input (ex: Windows.Gaming.Inout, Windows.UI.Input.Spatial, ...)
* Need to make sure we are not just working around Unity issues.
* This is targeting the base MRTK, not the Unity one (it's a plugin)


***


## Notes from 1/31/2018:

### **Uber shader update by Cameron and Josh:**
* Mimics Unity’s standard shader but achieves 60 fps on HoloLens
* UI look and feel is more like Holographic Shell and Fluent design techniques.
* Cameron to help add this to the MRTK Shaders and make it awesome!
* Goal is to easily share this shader out using NuGet even to other customers who may not need the full MRTK.
* Cameron to add blending modes for more control for designers.

### **OpenXR cross VR design:**
* Want to take a more drag and drop approach.
* Hide complex details as much possible
* Some folks prefer binaries but they cause grief for many developers. They want to see the code and play with it.
* Can we use NuGet package based approach for pay for play features?
* Unity’s new Scriptable objects are worth using here and investigating.
* Dependency injection is not very conducive for rapid prototyping.
* We want to support rapid prototyping with MRTK
* Look at Unity’s latest Input system which is an open source project. They have implemented OpenXR standard.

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
