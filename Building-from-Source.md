**Building on Windows for the Windows Operating System (x64-Debug, x64-Release, x86-Debug, x86-Release)**: 

To build the plugin on Windows most conveniently, follow these steps:

1. Open the project in Visual Studio (ensure the CMake addon is installed).
2. Run the 'build all' command. 
3. The CMakeLists.txt file is located in the "unity-vorbis/projects/CMake/" directory. 
4. Depending on the configuration selected in Visual Studio, the VorbisPlugin.dll will be found in "unity-vorbis/projects/CMake/out/build/[selected_configuration]". 
5. For instance, if the selected configuration is x64-Debug, then the VorbisPlugin.dll will be stored in the "unity-vorbis/projects/CMake/out/build/x64-Debug" folder.

**Building on Windows for the Android Operating System**:

Here's how you can build the project for Android:

1. Open the project in Android Studio (it's in the "unity-vorbis/projects/Android/" directory).
2. Ensure that both the Android SDK and Android NDK are installed. 
3. To build for multiple ABIs, add them to the build.gradle file as follows: `abiFilters 'armeabi-v7a', 'arm64-v8a', 'x86'`.
4. Run the 'Build->Make Project' menu item.
5. In case of a fatal error: 'ogg/ogg.h' file not found, this can be circumvented by copying the ogg.h and os_types.h files from the directory "unity-vorbis\dependency\ogg\include\ogg\" to "unity-vorbis\projects\Android\app\.cxx\cmake\debug\[TARGET_ABI]\ogg_build\include\ogg\".
6. If a linker error stating that vorbis_encode_init_vbr could not be resolved appears, open the "unity-vorbis\dependency\vorbis\lib\CMakeLists.txt" file and comment out the if(WIN32) and endif() lines. The code should look like this:
```
#if(WIN32)
    list(APPEND VORBIS_SOURCES vorbisenc.c)
#endif()
```
7. For some reason, the vorbis plugin developers only include the vorbisenc.c file for Windows. The code above will include this file in the Vorbis library.
8. By default, you'll get the debug versions of the libraries. To build the release versions, you need to run the Gradle task "compileReleaseSources". To do this, click the Gradle menu on the top right side of Android Studio and navigate to "Android->app->Tasks->build->compileReleaseSources".
9. The output libraries can be found in the following directories: ```unity-vorbis\projects\Android\app\build\intermediates\cmake\[debug OR release]\obj\[TARGET ABI]\```.

