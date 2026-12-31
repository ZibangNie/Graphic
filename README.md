# Graphics Assignment 2 — OpenGL Scene

A C++17 / OpenGL 3.3 Core real-time scene featuring a third-person character controller, orbit-follow camera, terrain + texturing, HDR-based sky (day/night), animated water, a fire particle system, and an imported GLB model.

[Build and run](#build-and-run) · [Package for Windows](#package-for-windows) · [Asset credits](#asset-attribution)

---

## Features

### Interaction
- **W / A / S / D** — move the player (movement relative to camera heading)
- **Right Mouse Button (drag)** — orbit camera around the player
- **Mouse Wheel** — zoom in / out
- **ESC** — quit

### Rendering
- **Terrain**: generated mesh terrain with tiled diffuse textures
- **Lighting**: directional + ambient lighting, driven by time-of-day
- **Sky**: day/night HDR environment maps, converted to cubemap at runtime
- **Water**: animated surface (shader-driven waves)
- **Particles**: billboard fire particles (lifetime + blending)
- **Imported model**: `boat.glb` (GLB / glTF 2.0)

---

## Repository Layout

### Source
```
src/
  glad.c
  main.cpp
  stb_image.h
  stb_image_impl.cpp
  tiny_gltf.h
  json.hpp

  core/
    Input.h
    Input.cpp

  environment/
    Environment.h/.cpp
    Sky.h/.cpp
    Sun.h/.cpp
    TimeOfDay.h/.cpp
    Water.h/.cpp
    Particles.h/.cpp

  render/
    Shader.h/.cpp
    Mesh.h/.cpp
    Model.h/.cpp
    LightingSystem.h/.cpp
    TextureUtils.cpp

  scene/
    Camera.h/.cpp
    Player.h/.cpp
    Terrain.h/.cpp
    SceneNode.h
    Renderable.h
    Transform.h
```

### Assets
```
assets/
  models/
    boat.glb

  shaders/
    basic.vert / basic.frag
    terrain.vert / terrain.frag
    water.vert / water.frag
    particle.vert / particle.frag
    model.vert / model.frag
    skybox.vert / skybox.frag
    equirect2cube.vert / equirect2cube.frag

  textures/
    rocky/ rocky_terrain_02_diff_2k.jpg
    sand/  sandy_gravel_02_diff_2k.jpg
    sky/
      syferfontein_0d_clear_puresky_4k.hdr
      qwantani_night_puresky_4k.hdr
```

---

## Requirements

- Windows 10/11
- GPU + driver supporting **OpenGL 3.3 Core**
- **CMake ≥ 3.20**
- C++17 compiler (MSVC recommended)

### Third-party libraries
- GLFW (window/input)
- GLM (math)
- GLAD / stb_image / tinygltf / nlohmann json are included in-source

## Build and run

The following PowerShell commands assume Visual Studio 2022 with the C++ desktop workload, CMake, and a bootstrapped vcpkg installation. Set `VCPKG_ROOT` to the vcpkg installation directory. Start in the repository root.

```powershell
& "$env:VCPKG_ROOT\vcpkg.exe" install glfw3:x64-windows glm:x64-windows
cmake -S . -B build -G "Visual Studio 17 2022" -A x64 "-DCMAKE_TOOLCHAIN_FILE=$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build build --config Release
.\build\Release\Graphic_Assignment2.exe
```

If CMake already finds GLFW and GLM, omit the vcpkg installation command and the toolchain argument. Use a fresh build directory when switching toolchains.

The application searches the working directory and its parents for `assets/`. Set your IDE's working directory to the repository root. A successful launch shows textured terrain, water, sky, a boat and a campfire. Drag with the right mouse button to orbit, then press **Esc** to exit.

## Package for Windows

After the Release build, install into a directory outside the checkout. This lets you test for missing files without accidentally loading assets from the source tree.

```powershell
cmake --install build --config Release --prefix ..\Graphic-release
Push-Location ..\Graphic-release
try { .\Graphic_Assignment2.exe } finally { Pop-Location }
```

Keep the executable, README and `assets/` together. CMake also installs the GLFW DLL when the Windows `glfw` target is a shared library. A machine without the development tools may need the matching Microsoft Visual C++ runtime. Test the folder on the target machine before distributing it.

---

## Asset Attribution

- **HDR skies + terrain textures**: Poly Haven  
  Files:
    - `assets/textures/sky/syferfontein_0d_clear_puresky_4k.hdr`
    - `assets/textures/sky/qwantani_night_puresky_4k.hdr`
    - `assets/textures/rocky/rocky_terrain_02_diff_2k.jpg`
    - `assets/textures/sand/sandy_gravel_02_diff_2k.jpg`

- **Boat model (Minecraft-style)**: Sketchfab  
  File:
    - `assets/models/boat.glb`

Source sites (for reference):
- https://polyhaven.com/
- https://sketchfab.com/

---

## Notes / Limitations

- Visual output (exposure/brightness) may vary slightly across GPUs/drivers due to HDR environment maps and tone mapping defaults.
