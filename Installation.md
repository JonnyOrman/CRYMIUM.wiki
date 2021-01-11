## Install the renderer sub process to CRYENGINE

- Find the directory containing the built CRYMIUM sub process files (e.g. C:/git/CRYMIUM/build/Crymium.SubProcess/Debug)
- Copy the following contents of the directory into the CRYENGINE bin directory (e.g. C:/Program Files (x86)/Crytek/CRYENGINE Launcher/Crytek/CRYENGINE_5.6/bin/win_x64):
	- locales
	- swiftshader
	- cef.pak
	- cef_100_percent.pak
	- cef_200_percent.pak
	- cef_extensions.pak
	- chrome_elf.dll
	- Crymium.SubProcess
	- d3dcompiler_47.dll
	- devtools_resources.pak
	- icudtl.dat
	- libcef.dll
	- libEGL.dll
	- libGLESv2.dll
	- snapshot_blob.bin
	- v8_context_snapshot.bin

## Install the CRYMIUM plugin to a CRYENGINE project

### Create a CRYENGINE project

- Open the CRYENGINE Launcher and create a new Third Person Shooter C++ project.
- Close the CRYENGINE Editor window that opens.

### Generate the CRYENGINE project's `CMakeLists.txt` file and modify it to include CRYMIUM in the build

- In the newly created project's root directory right click `Game.cryproject` and select `Generate Solution`.
- Close the console window that opens. This will generate a `CMakeLists.txt` file in the project's `Code` directory.
- Open the newly created `Code/CMakeLists.txt` file and look for the section where the include directories are added. It should look like this:
```
target_include_directories(${THIS_PROJECT}
PRIVATE
    "${CRYENGINE_DIR}/Code/CryEngine/CryCommon"
    "${CRYENGINE_DIR}/Code/CryEngine/CryAction"
    "${CRYENGINE_DIR}/Code/CryEngine/CrySchematyc/Core/Interface"
    "${CRYENGINE_DIR}/Code/CryPlugins/CryDefaultEntities/Module"
)
```
- Add the path to the CRYMIUM code and the path to the CEF directory in your cloned CRYMIUM directory:
```
target_include_directories(${THIS_PROJECT}
PRIVATE
    "${CRYENGINE_DIR}/Code/CryEngine/CryCommon"
    "${CRYENGINE_DIR}/Code/CryEngine/CryAction"
    "${CRYENGINE_DIR}/Code/CryEngine/CrySchematyc/Core/Interface"
    "${CRYENGINE_DIR}/Code/CryPlugins/CryDefaultEntities/Module"
    "C:/git/CRYMIUM/Code"
    "C:/git/CRYMIUM/build/third_party/cef/cef_binary_79.1.27+gd2449e5+chromium-79.0.3945.117_windows64"
)
```
- Now find the custom section at the bottom of the file:
```
#BEGIN-CUSTOM
# Make any custom changes here, modifications outside of the block will be discarded on regeneration.
#END-CUSTOM
```
- In the custom section Link `Crymium.lib` to the project:
```
#BEGIN-CUSTOM
# Make any custom changes here, modifications outside of the block will be discarded on regeneration.
target_link_libraries(Game PUBLIC "C:/git/CRYMIUM/build/Crymium/Debug/Crymium.lib")
#END-CUSTOM
```

- CRYMIUM requires C++17 or higher. Add a setting in the custom section to use C++17:
```
#BEGIN-CUSTOM
# Make any custom changes here, modifications outside of the block will be discarded on regeneration.
target_link_libraries(Game PUBLIC "C:/git/CRYMIUM/build/Crymium/Debug/Crymium.lib")
set_target_properties(Game PROPERTIES CXX_STANDARD 17)
#END-CUSTOM
```

### Build the project

- In the directory of the CRYENGINE project, open a command prompt and create a build directory:
```
mkdir build
```
- Change to the new `build` directory:
```
cd build
```
- Use CMake to create a solution for the project:
```
cmake -G "Visual Studio 16" -A x64 ../code
```
- Open `build/Game.sln` in Visual Studio.
- In the main menu select Build > Build Solution.

## Add Crymium.dll
- Find the built `Crymium.dll` plugin (e.g. C:/git/CRYMIUM/bin/win_x64/Crymium.dll)
- Copy `Crymium.dll` into your project's bin directory (e.g. C:/git/MyCrymiumProject/bin/win_x64)
- Open your project's `Game.cryproject` file in a text editor and find the plugins section, which should look like this:
```
"plugins": [
			{ "guid": "", "type": "EType::Native", "path": "CryDefaultEntities" },
			{ "guid": "", "type": "EType::Native", "path": "CrySensorSystem" },
			{ "guid": "", "type": "EType::Native", "path": "CryPerceptionSystem" },
			{ "guid": "", "type": "EType::Native", "path": "bin/win_x64/Game.dll" },
			{
				"guid": "",
				"type": "EType::Native",
				"path": "CryGamePlatform",
				"platforms": [ "PS4" ]
			}
		]
```
- Add the CRYMIUM plugin just before the Game plugin:
```
"plugins": [
			{ "guid": "", "type": "EType::Native", "path": "CryDefaultEntities" },
			{ "guid": "", "type": "EType::Native", "path": "CrySensorSystem" },
			{ "guid": "", "type": "EType::Native", "path": "CryPerceptionSystem" },
			{ "guid": "", "type": "EType::Native", "path": "bin/win_x64/Crymium.dll" },
			{ "guid": "", "type": "EType::Native", "path": "bin/win_x64/Game.dll" },
			{
				"guid": "",
				"type": "EType::Native",
				"path": "CryGamePlatform",
				"platforms": [ "PS4" ]
			}
		]
```

- In Visual Studio right click `GameLauncher` in the Solution Explorer and select `Debug > Start New Instance` to make sure the game works.

CRYMIUM is now installed and ready to use in your project!