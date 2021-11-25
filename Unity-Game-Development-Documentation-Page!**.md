**Welcome to the unity-vr-polsl Documentation Page!**

Note: This Page will be used to provide Documentation on the progress of Work done so far from the Last Presentation by **Facebook Oculus Group** for **Augmented and Virtual Reality System Course (AaVRS Course)**

**This Document will provide details relating to the Game development carried out in a procedural and step wise manner.**

Below are breakdown of the components, codes with their objectives making up our entire Game:

Percentages of Programming Languages used: **(a.) C# - 77.8% (b) GLSL (Khronos high-level shading languages) - 19.7% (c) C++ - 2.5%**

**Folders:**
1. **Asset:** Contains all relevant asset objects required for the game; The contents of our Project window
 in the Editor correspond directly to the contents of the Assets folder, if we wish to use API functions, it is assumed that everything is located in our project Assets folder, and so it is obligatory to be mentioned explicitly. Though, in some functions we do need to have the Assets folder included as part of a pathname. Asset Folder use case: e.g. Adding new hands, removing lasers, lowering speed and adjusting break sounds

2. **Library:** Contains all dependency objects required for the game to function properly and it is the default location our project is installed into; our default Library Location was used for the oculus installation and can be changed to if we have another preferred drive. Installed apps can be moved between existing locations locations, also, it is possible to add, remove or delete Library Locations to save apps and files for Oculus Rift S or Rift to different locations on our machine. Library use case: e.g. Adding new hands, removing lasers, lowering speed and adjusting break sounds (it work hand-in-hand with Asset Folder in 1 above),

3. **Logs:** Contains logs of all activity of Oculus S and Rift, carried out during the development and execution of the game to help with snapshots, events and recovery and restore point objectives as well image.

4. **Packages:** contains all compiled and finished codes packaged to become executable e.g. shooting, scenario and scenery implementation packaged together

5. **Temps:** contains all unfinished or running packages that are existing on a runtime or session until fully rendered and completed, it can serve as a fail-safe location for unity project. 

6. **UserSettings:** Contains all settings that relates to RBAC: Role-Based Access Control to handle access level for users created with their privileges as maybe appropriate.

**Executable Objects**

7. **Assembly-CSharp-Editor.csproj:** This is an Assembly editing program object written in C Sharp, by default, Unity compiles almost all of our game scripts into the predefined assembly, **Assembly-CSharp.dll**. (Unity also creates a few smaller, specialized predefined assemblies.)which is to help with editing purpose e.g. Adding new hands, removing lasers, lowering speed and adjusting break sounds.

8.**Assembly-CSharp.csproj:** This is an Assembly program object written in C Sharp, which by default, Unity compiles almost our game scripts into the predefined assembly, **Assembly-CSharp.dll**. (Unity also creates a few smaller, specialized predefined assemblies.) which is the to handle the following use case: e.g. Adding new hands, removing lasers, lowering speed and adjusting break sounds.

9.**AssistantCoreSDKEditor.csproj:** This is an assistant component responsible for editing the C Sharp Software Development Kit (SDK) to handle the following; build, extend and distribute further virtual reality experiences on the Oculus platform while targeting Oculus Rift, Oculus Quest and Oculus Go: e.g. Adding new hands, removing lasers, lowering speed and adjusting break sounds.

10. **AssistantCoreSDKRuntime.csproj:**  This is an assistant component responsible for runtime capability e.g. .NET for C Sharp Software Development Kit (SDK) to handle the following: e.g. Adding new hands, removing lasers, lowering speed and adjusting break sounds.

11. **ControllerSample.csproj:** This object is a controller sample in C Sharp that is used to adapt a customization controller for this unity game project, Unity CustomControllers sample scene implemented from custom controller models as a user’s hands. Oculus Avatars that has the ability to hold controllers, but we implemented trying not to use Avatars. e.g user has a pair of custom controllers that can be moved around. There are no hands, but the buttons and triggers do react when pressed. The goal of this; is to help use the prefabs and components that make custom controllers work. Sample scene was used as a starting point for our game. e.g. shooting, scenario and scenery implementation package.

12. **Facebook.Wit.Editor.csproj:** This is the proprietary Facebook's Wi.AI acquisition drive with component responsible for editing and redesigning of AI and voice related capabilities through C Sharp project to handle the following: e.g. Adding new hands, removing lasers, lowering speed and adjusting break sounds, Simulating Emotion and Expressions, Creating Social Presence

13. **Facebook.WitAI.csproj:** This allow for the use of a platform called the Presence Platform, a new way of creating mixed reality experiences for the Oculus Quest virtual reality headset. It includes a suite of AI tools used to make the mixed reality experience more immersive and helping to combine the virtual world with physical reality. The system includes three main tool sets: Insight SDK, Interaction SDK, and Voice SDK. Wit AI being a natural language platform, can enable an hands-free virtual experience. That allows for the creation of Voice Navigation & Search functions, as well as a Voice FAQ so players can access by asking a question i.e. Voice-Drive Gameplay could even be implemented giving users the ability to utilize their voice while playing a game, such as when talking with an avatar or casting a voice-activated spell for example

14. **Oculus.AudioManager.Audio.Editor.csproj:** This is the proprietary Facebook Oculus Audio Manager Editor components responsible for audio adjustment, enhancement and editing in the C Sharp project e.g Adding new hands, removing lasers, lowering speed and adjusting break sounds.

15. **Oculus.AudioManager.Utils.Editor.csproj:** This is the proprietary Facebook Oculus Audio Manager Utility Editor components responsible for audio adjustment, enhancement and editing in the C Sharp project e.g Adding new hands, removing lasers, lowering speed and adjusting break sounds.

16. **Oculus.AudioManager.csproj:** The Oculus Audio Manager was implemented to provide sound effect management that is external to Unity scene files used. This provided us the audio workflow benefits as well as providing the ability to group sound effect events together for greater flexibility. The Audio Manager provides greater control over your audio compared to using AudioSource components: which does the followings: 1. It enable the grouping of sound effects together for volume control and other collective sound parameters and functions. 2. Sound trigger events by an external reference is possible, instead of a Unity scene object. Pros: As an audio designer, it is possible to develop and iterate upon a sound event without interruption while other team members are actively working on the scene. It is not mandatory to merge and resolve changes with those of other team members, because each user changes are external to the scene. 3. When firing a sound event, we have more variety in control options, for example, different volume curves that behave differently from the ones available in the stock AudioSource component. Bottomline, the basic premise is that it can allow the creation of sound effect groups as collections of sound effects that share common parameters. Each sound effect defined is a sound event that can be played back using the class SoundFXRef.

17. **Oculus.LipSync.Editor.csproj:** This is the Oculus LipSync Editor that provided our developer team the extensive tools to edit as appropriate the ability to build engaging social experiences in virtual reality with in-game avatars that feel make it look alive e.g Adding new hands, removing lasers, lowering speed and adjusting break sounds. 

18. **Oculus.LipSync.csproj:** This is the Main Oculus LipSync that provided our developer team the extensive tools to  build engaging social experiences in virtual reality with in-game avatars that feel make it look alive e.g Adding new hands, removing lasers, lowering speed and adjusting break sounds. 

19. **Oculus.Platform.Editor.csproj:** This is Facebook Oculus's Platform Editor that provide the editing platform environment to deploy unity and make editing as appropriate  e.g Adding new hands, removing lasers, lowering speed and adjusting break sounds. 

20. **Oculus.Platform.csproj:** This is Facebook Oculus's main Platform that provide the development and coding environment to deploy and implement unity as appropriate  e.g Adding new hands, removing lasers, lowering speed and adjusting break sounds. 

21. **Oculus.Spatializer.Editor.csproj:** Unity natively supports Audio Spatializers Editor for virtual reality (VR) projects editing. Audio Spatializers Editor allow the possibility of amending the way audio is transmitted from an audio source into the surrounding space. Unity natively supports Audio Spatializers Editor for virtual reality (VR) projects editing . Audio Spatializers Editor allows changing the way audio is transmitted from an audio source into the surrounding space. e.g Adding new hands, removing lasers, lowering speed and adjusting break sounds. 

22. **Oculus.Spatializer.csproj:** Unity natively supports Audio Spatializers for virtual reality (VR) projects. Audio Spatializers change the way audio is transmitted from an audio source into the surrounding space: the plugin takes the source and regulates the gains of the left and right ear contributions based on the distance and angle between the AudioListener and the AudioSource. Enabling these plugins through the Audio settings (menu: Edit > Project Settings, then select the Audio category) using the Spatializer Plugin dropdown menu. The native plugins can be used with or without VR mode enabled. e.g Adding new hands, removing lasers, lowering speed and adjusting break sounds. 

23. **Oculus.VR.Editor.csproj:** Virtual Reality editing is a newer way of creating a video masterpiece,but it is still just video footage in a timeline and in generic default form. But editing our video footage to be equirectangular was possible using the VR editor, which provide us the ability to slice, trim, color our footage in a very similar way to normal footage. e.g Adding new hands, removing lasers, lowering speed and adjusting break sounds. 


24. **Oculus.VR.Scripts.Editor.csproj:** Oculus Script development can be done on Script Gizmo, and the tools is used extensively to build a mini game. However, its editor allow the possibility of editing the Oculus script editing as approppriate. e.g Adding new hands, removing lasers, lowering speed and adjusting break sounds. 

25. **Oculus.VR.csproj:** This is the main Virtual Reality C Sharp environment that allows the programming, customization and customization of the VR headset (Rift, Quest etc) to give the real immersive virtual Reality environment. e.g Adding new hands, removing lasers, lowering speed and adjusting break sounds. 

25. **README.md:** The oculus project README file contains information about other files in this project's directory and archive of our Oculus software prepared in a simple plain text file called READ.ME for the purpose of initial commit.

26. **VR_AVRS_PROJECT.sln:** This is the main application solution that is executable to see how the game really function with its sln extension, implying a solution, which can be better explained as a structure file used for the organization of this Oculus projects in Microsoft Visual Studio. e.g. shooting, scenario and scenery implementation package.

27. **VoiceSDK.Editor.csproj:** This component provide the additional capability to make our oculus game more fun with possibility of having a chat function with other players. Previous games versions have including voice chat services for years but Unity seems limited with options. hence, we implemented our voice SDK through Agora Voice SDK for Unity selected from Unity Asset Store. It makes provisioning or a  game sample app to go live is now easier and faster, taking less than 10 minutes if all dependencies are in place adequately.e.g. shooting, scenario and scenery implementation package.

28. **VoiceSDK.Runtime.csproj:** This component provide the runtime capability (.NET) to make our Oculus game run on the required .NET environment to make game development more fun with possibility of having a chat function with other players. Previous games versions have including voice chat services for years but Unity seems limited with options. hence, the voice SDK can alternatively be done through Agora Voice SDK with the required runtime for Unity games. e.g Adding new hands, removing lasers, lowering speed and adjusting break sounds.