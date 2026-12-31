
<img width="2239" height="960" alt="11" src="https://github.com/user-attachments/assets/a242f593-0e44-4e50-b2bc-3595e8243d09" />


# 🎥 VR Vision-Recorder

**Record what your eyes see in VR.** Video and screenshots of the real in-headset view, straight from the game, in small files at full quality.

Works with any headset on Windows through **OpenXR** and **SteamVR**. No install, no account, no restart of your game.

<img width="1873" height="1077" alt="2026-12-31 18_56_21-000---MA FILE" src="https://github.com/user-attachments/assets/63ecdeca-6133-4b82-9c71-89862d42c589" />



---

## 🚀 Quick start

| Step | What to do |
|:---:|---|
| 1️⃣ | Unzip the folder anywhere and run **VR Vision-Recorder.exe** |
| 2️⃣ | Say **Yes** when Windows asks once (this turns on OpenXR capture) |
| 3️⃣ | Start your VR game, or leave it running. The app finds it by itself |
| 4️⃣ | Press **Numpad 0** to start or stop a video, **Numpad 1** for a screenshot |

That is all. You can stay in the headset: a sound tells you when recording starts and stops.

> 💡 Updating? Unzip the new version over the old folder, so your settings stay and Windows does not ask again.

---

## ✨ Features

| | Feature | What it does |
|:---:|---|---|
| 👁️ | **Real eye view** | Left eye, right eye, or both eyes as full side-by-side (SBS) |
| ⚡ | **Captures running games** | Joins a VR game that is already running. No restart |
| 🎬 | **Small, sharp video** | HEVC, AV1 or H.264 on your graphics card, with HandBrake's settings as the guide |
| 📸 | **Screenshots** | PNG (exact) or JPG (small), full eye resolution |
| 🔊 | **Sound** | Game sound and optional microphone, kept in sync |
| 🖼️ | **Shapes** | Whole eye, square or 16:9 crop, with ambient light or black bars to fill 16:9 |
| 🥽 | **Every lens** | Canted, tall and wide headsets (Pimax, Index and others) are straightened |
| 🪞 | **Desktop mirror** | Live view in the app and in its own window |
| ⌨️ | **Hotkeys in the game** | Seen in the background and inside the game, also when the game runs as administrator |
| 🎨 | **Themes** | Eight colour themes plus your own three colours |
| 🔔 | **Sounds** | Six record sounds and five screenshot sounds |
| 📂 | **Your folders** | Separate save locations for videos and screenshots |

---

## 🎮 What it can record

| Game uses | Started after the app | Already running |
|---|:---:|:---:|
| OpenXR + Direct3D 11 | ✅ | ✅ |
| OpenXR + Direct3D 12 | ✅ | ✅ |
| OpenXR + Vulkan | ✅ | ✅ ¹ |
| OpenXR + OpenGL | ✅ ² | ✅ ² |
| SteamVR (OpenVR), any graphics API, also DX9 and DX10 games | ✅ | ✅ |
| VR mods (UEVR, REFramework, GOTGVR / XrBridge and others) | ✅ | ✅ |
| Games that talk to the Oculus software directly | ❌ | ❌ |

¹ When OpenXR capture was on before the game started (step 2 above).
² Written, but not tested on real hardware yet.

DX9 and DX10 games have no OpenXR mode of their own: they reach the headset through SteamVR or a mod, and both are covered.

---

## ⌨️ Hotkeys

| Key | Action |
|---|---|
| **Numpad 0** | Start or stop video |
| **Numpad 1** | Take a screenshot |
| *not set* | Open or close the mirror window |
| *not set* | Switch eye |

Change them in the **Keys** tab. They work with Num Lock on or off.

---

## 🛠️ If something does not work

| You see | Do this |
|---|---|
| "…is running in VR without capture" | Press **Capture it now**, or turn on *Setup → Capture VR games by itself* |
| "This game could not be joined while it runs" | Start the game once with OpenXR capture on |
| "The game runs on another graphics card" | Press the button that switches to that card |
| No picture from a SteamVR game | Make sure SteamVR is running |
| A hotkey does nothing | *Setup → Restart as administrator* |
| Anything else | Send the files in the **logs** folder |

> ⚠️ Joining a running game loads the capture layer into it. Turn *Capture VR games by itself* off for online games with anti-cheat.

---

## 🧰 Build from source

Cross-compiled on Linux with mingw-w64:

```
bash build.sh
```

The result is in `dist/`. `src/app` is the app, `src/layer` the capture layer (OpenXR layer, Vulkan layer and the join code in one DLL), `test/` the stand-ins used for testing.

---

## 🙏 Credits

| Project | Used for | Licence |
|---|---|---|
| [OpenXR SDK](https://github.com/KhronosGroup/OpenXR-SDK) (Khronos) | OpenXR headers and loader interface | Apache 2.0 |
| [OpenVR SDK](https://github.com/ValveSoftware/openvr) (Valve) | SteamVR picture | BSD 3-Clause |
| [Vulkan Headers](https://github.com/KhronosGroup/Vulkan-Headers) (Khronos) | Vulkan capture | Apache 2.0 / MIT |
| [Dear ImGui](https://github.com/ocornut/imgui) (Omar Cornut) | The user interface | MIT |
| [MinHook](https://github.com/TsudaKageyu/minhook) (Tsuda Kageyu) | Joining running games | BSD 2-Clause |
| NVENC header (NVIDIA, FFmpeg nv-codec-headers) | Video encoding on NVIDIA cards | MIT |
| Rajdhani (Indian Type Foundry) | The font | SIL OFL 1.1 |
| [HandBrake](https://handbrake.fr) | Guide for the encoder settings | not included |

Full licence texts are in the `licenses` folder.
