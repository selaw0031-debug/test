# My Custom Mod

Generated with GeodeBlocks!

## Included Files
- `src/main.cpp`: Your generated mod C++ code.
- `mod.json`: Geode mod metadata and resource configuration.
- `CMakeLists.txt`: CMake build configuration for Geode SDK.
- `.github/workflows/build.yml`: Ready-to-run GitHub Actions workflow that automatically compiles your `.geode` file for iOS, Windows, and Android.
- `resources/`: Drop any custom `.png` sprites you referenced in your blocks into this folder before building.

## How to Build on iPad (via GitHub Actions)
1. Extract this `.zip` file on your iPad (in the Files app, just tap the zip file).
2. Create a new repository on GitHub and upload all the extracted files (making sure `.github/workflows/build.yml` is included).
3. Go to the **Actions** tab in your GitHub repository and run the **Build Geode Mod** workflow.
4. Once complete, download the **ios** artifact zip to get your compiled `yourname.my-custom-mod.geode` file!
