<img width="800" alt="VH_Wiki_Logo" src="https://github.com/user-attachments/assets/4723fc97-e188-46dd-951d-be494613ba60" />

Welcome to the [Virtual Handheld] wiki!



# What is [VH]?

Virtual Handheld (or VH) is a [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) overlay app that helps you play non-VR games in VR!

# Why is [VH]?

> "we do these things not because they are easy, but because we thought they were going to be easy"
>
> — Maciej Cegłowski

# How do I get it?

VH is available on itch.io and Steam!
- [Get VH on itch.io!](https://zanycatxr.itch.io/vh)
- [Get VH on Steam!](https://store.steampowered.com/app/2622140/Virtual_Handheld_VR_Gaming_Overlay/)

# How do I use it?

For new VH users, see the [First Startup Guide](https://github.com/zanycatXR/VH-docs/wiki/First-Startup-Guide)!

# How does it work?

The core functionality of VH can be broken up into parts:

## Input

### Virtual Input

_Main article: [Virtual Input](https://github.com/zanycatXR/VH-docs/wiki/Virtual-Input)_

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/c1c64d73-0818-43f2-bfa2-fcdbbaac42f4" />

VH can convert VR controller input into input that non-VR games can understand:
- keyboard
- mouse
- gamepad (Xbox 360 or PS4; ViGEm Bus Driver required!)

VH input bindings or "virtual inputs" can be used together to play virtually any game. However, some games (such as those with anti-cheat, require administrator privileges, or use incompatible input types) may not be compatible.

VH can also block VR controller input from reaching other VR apps. This prevents your avatar from moving, jumping, grabbing or interacting while you have the handheld toggled on.

> [!NOTE]
> On first startup, check the Welcome screen in the VH settings to make sure all the input issues are cleared!

To edit VH input:
- For bindings, click the "Bindings" tab in the VH settings and follow the on-screen instructions!
- For more advanced input settings, see `VH Settings > General > Input/Output`

### Physical Input

Virtual Handheld supports a **Physical Input** mode that allows you to use a real gamepad instead of a virtual one to play non-VR games.

To see which physical gamepads are compatible and how to use them, please see [this page](https://github.com/zanycatXR/VH-docs/wiki/Supported-Hardware#gamepads).

## Display

VH creates overlays that are rendered and composited on top of other VR apps. These overlays are local to your machine, so other users can't see them!

Games running on your desktop can be captured can displayed to the handheld overlays. By default it captures your main display, but you can capture a different display or a specific window. Screens settings can be configured in `VH Settings > Screens`!

You can capture up to two displays or windows at once by enabling the Top Screen. (If you need to capture more than two things at once, there are plenty of other VR desktop overlay apps available!)

Side-by-Side 3D content can be be displayed on the handheld screens. Note that VH itself does not inject stereoscopic 3D compatibility into games, so your game has to support it and have it enabled to use this feature!

## OSC

[OpenSoundControl](https://opensoundcontrol.stanford.edu/) (or OSC) is an open communication standard that is supported by some apps (especially social VR apps) that allow different programs to communicate with each other!

VH's OSC features include **avatar parameters** which allow you to animate a compatible prop on your avatar, and **chatbox messages** which tell other users that you are playing a game on VH!

For more detailed documentation on VH's OSC capabilities, see the [OSC Reference Guide](https://github.com/zanycatXR/VH-docs/wiki/OSC-Reference-Guide)!

(wip)