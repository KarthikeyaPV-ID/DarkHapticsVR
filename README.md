# Dark Haptics VR Final Build 

Packaged Windows build of the experience (Unreal Engine).

## Download and run

1. Go to the [Releases](../../releases) page and download the latest `DH_FinalBuild_Windows.zip`.
2. Unzip it anywhere (about 1.5 GB extracted). Avoid paths with OneDrive sync if possible.
3. Run `Windows/Test_2.exe`.
   - If it fails to start, first run `Windows/Engine/Extras/Redist/en-us/UEPrereqSetup_x64.exe` once to install prerequisites.

## Requirements

- Windows 10/11, 64-bit
- A GPU with up-to-date drivers (DirectX 12 / Vulkan capable)
- Meta Quest 3 headset connected to the PC via Quest Link or Air Link (only tested on Quest 3; other headsets are untested)
- Meta Quest Touch motion controllers (required; hand tracking and gamepads are not supported). Haptic feedback is delivered through the controllers.
- Meta Quest PC app (Meta Horizon Link) installed and running before launch

## Notes

The game files are not stored in the git repository itself because they exceed GitHub's 100 MB per-file limit. They are attached to Releases instead.
