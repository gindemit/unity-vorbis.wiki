# Installation Guide for Unity Vorbis Plugin

The Unity Vorbis Plugin is simple to install and integrate into your Unity projects. This guide will walk you through the steps to get you up and running in no time.

## Requirements

- Unity version 2019.4 or higher
- Supported platforms: Windows, Mac OSX, Android, iOS, and Linux

## Installation via Unity Package Manager

1. **Open Package Manager**:
   - Open your Unity project.
   - Navigate to `Window` > `Package Manager`.

2. **Add package from git URL**:
   - Click the `+` button in the top-left corner of the Package Manager window.
   - Select `Add package from git URL...`.

3. **Enter the package URL**:
   - Copy and paste the following URL into the text field:
     ```
     https://github.com/gindemit/unity-wrapper-vorbis.git?path=/unity/unity-project-vorbis/UnityClient/Assets/VorbisPlugin/#0.3.1
     ```
   - Click `Add`.

4. **Wait for installation**:
   - Unity will download and install the package automatically.
   - Once complete, the plugin will appear in your Package Manager under "Packages - Custom".

## Verify Installation

After installation, you can verify that the plugin is correctly installed by:
- Checking the Package Manager for the `Vorbis Plugin` package
- Looking for the `OggVorbis` namespace in your C# scripts

## Assembly Definition Files (Optional)

If you are using assembly definition files (`.asmdef`) in your project:
- Open your `.asmdef` file in Unity
- Add `VorbisPluginImpl` to the `References` list to access the plugin's API

You have now successfully installed the Unity Vorbis Plugin! You can start using the plugin's functions to load, save, and manipulate OGG Vorbis audio files in your Unity project.

## Next Steps

For detailed instructions on how to use the plugin, visit our [Usage Guide](https://github.com/gindemit/unity-wrapper-vorbis/wiki/Usage-Guide) or check out the [API Reference](https://github.com/gindemit/unity-wrapper-vorbis/wiki/API-Reference).