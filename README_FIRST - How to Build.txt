CSC1060 Capstone - Black Hole Sim - Visual Studio Build
=======================================================

Everything needed to compile is in this folder, including the SDL2 library
(deps\SDL2). Nothing needs to be downloaded or installed.

Requirements: Visual Studio 2022 or 2026 with the
"Desktop development with C++" workload.


HOW TO BUILD AND RUN
--------------------
1. Extract this zip anywhere.
2. Double-click BlackHoleSim.sln to open it in Visual Studio.
3. Press Ctrl+F5 (Debug > Start Without Debugging).
   Visual Studio compiles the project and runs it.

That's it. The configuration is already set to Release | x64. That is the
only configuration, so there is nothing to choose.

The compiled program goes to:  bin\Release\BlackHoleSim.exe
SDL2.dll is copied next to it automatically after each build.

Optional: to build without running, use Build > Build Solution (Ctrl+Shift+B).


CONTROLS
--------
Left / Right   Yaw (orbit) around the black hole
Up / Down      Pitch around the black hole
q / e          Move the camera closer / farther
s              Save a screenshot (saved next to the .exe)
Esc            Quit

This is a CPU ray tracer, so it renders a few frames per second, not 60.
That is expected.


IF SOMETHING GOES WRONG
-----------------------
* "The build tools for v143/v145 cannot be found" (or a "Retarget Projects"
  prompt): right-click the project in Solution Explorer > Retarget Projects,
  then accept the defaults. The project normally picks the right toolset
  for VS 2022 or VS 2026 on its own.
* "Windows SDK version ... was not found": same fix as above.
* One warning about <format> being C++20-only is expected and harmless.


WHAT'S IN THIS FOLDER
---------------------
BlackHoleSim.sln / .vcxproj   Visual Studio solution and project
src\, include\, raytrace\     Program source code
qbLinearAlgebra\              Vector math header used by the program
deps\SDL2\                    SDL2 2.32.10 headers, import library and DLL
                              (x64, zlib license - see deps\SDL2\LICENSE.txt)
CMakeLists.txt                The original CMake build used on Linux
                              (not needed for Visual Studio)
README.md, docs\              Project write-up

The project settings that Windows/MSVC needs are already in the project file.
No source edits are required:
  - C++17
  - _USE_MATH_DEFINES   (MSVC only defines M_PI when this is set)
  - SDL_MAIN_HANDLED    (the program supplies its own main())
  - links SDL2.lib from deps\SDL2\lib\x64
