# Setting up
0. After finding an appropriate issue to fix
1. Clone the repo
`git clone https://github.com/Arda-Computer/Arda`
2. Open Arda using Unity 2021 LTS
Set the platform to Android in Unity Hub before you open the project for the first time so you do not have to import assets twice
3. Add [3D WebView for Android with Gecko Engine (Web Browser)](https://assetstore.unity.com/packages/tools/gui/3d-webview-for-android-with-gecko-engine-web-browser-158778) to the project
4. Connect an Oculus headset to the computer, activate Oculus Link, then press play in Unity
If you stay in your Oculus home after pressing play in Unity, try restarting Unity while keeping the Oculus link connected, then press play again
5. To build, go to build and build to wanted platform


# Arda file structure
Core Arda files and folders are found in `Assets/Arda`:
1. Materials - terrain, shaders, materials, cube maps, skyboxes
2. Prefabs - cross-scene elements and those frequently instantiated
3. Resources - media, icons, images
4. Scenes - login, rooms
5. Scripts

# Arda component structure
Each of the folders above contains the core Arda components:
1. [Browser](https://github.com/Arda-Computer/Arda/wiki/Browser)
2. [Inputs](https://github.com/Arda-Computer/Arda/wiki/Inputs)
3. [Bridge](https://github.com/Arda-Computer/Arda/wiki/Bridge)
4. [Environment](https://github.com/Arda-Computer/Arda/wiki/Environment)
