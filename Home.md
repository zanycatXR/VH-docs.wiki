Welcome to the [Virtual Handheld] wiki!

# What is [VH]?

Virtual Handheld (or VH) is a [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) overlay app that helps you play non-VR games in VR!

# How do I get it?

VH is available on itch.io and Steam!
- [Get VH on itch.io!](https://zanycatxr.itch.io/vh)
- [Get VH on Steam!](https://store.steampowered.com/app/2622140/Virtual_Handheld_VR_Gaming_Overlay/)

# How do I use it?

You can launch VH through your Steam library under the "Software" category, or by running the application (`.exe`) file in the install location! (VH can be launched before or after other VR apps, but preferably while SteamVR is already running!)

NOTE: It is recommended to first install the [ViGEm Bus Driver](https://github.com/nefarius/ViGEmBus) for gamepad simulation. You can launch the installer via the launch option on Steam or by running the installer from the install location. You can also download it [here](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0).

If you want VH to start up automatically when you start SteamVR, go to `SteamVR Settings > Startup/Shutdown > Choose Startup Overlay Apps` and toggle on Virtual Handheld!

Before playing games, you want to configure your VH settings:
- To change VH settings in VR, press the "system" button on your VR controller to bring up the SteamVR dashboard, then click the [VH] icon to bring up the VH settings
- To change VH settings on your desktop, double click the taskbar tray icon with the [VH] logo. (You may need to show hidden icons by pressing the ^ arrow by the sound and network icons next to your system clock)

Resolve all the issues on the Welcome screen first, then set your [input bindings](#virtual-input) in the "Bindings" tab.

Once you have your inputs set up you can launch your non-VR game. You can do this via the Steam Library built-in to SteamVR, or via your desktop.

By default, you can double tap your VR controllers together to toggle the [handheld overlay](#display)!

# How does it work?

The core functionality of VH can be broken up into parts:

## Input

### Virtual Input

VH can convert VR controller input into input that non-VR games can understand:
- keyboard
- mouse
- gamepad (Xbox 360 or PS4; ViGEm Bus Driver required!)

VH input bindings or "virtual inputs" can be used together to play virtually any game. However, some games (such as those with anti-cheat, require administrator privileges, or use incompatible input types) may not be compatible.

VH can also block VR controller input from reaching other VR apps. This prevents your avatar from moving, jumping, grabbing or interacting while you have the handheld toggled on.

NOTE: On first startup, check the Welcome screen in the VH settings to make sure all the input issues are cleared!

To edit VH input:
- For bindings, click the "Bindings" tab in the VH settings and follow the on-screen instructions!
- For more advanced input settings, see `VH Settings > General > Input/Output`

### Physical Input

VH also supports a "physical input" mode. This allow you to use a real gamepad instead of a simulated one to play games on VH!

If you haven't connected a virtual gamepad yet (see Bindings menu) then you can enable Physical Input mode by pressing any button on a supported gamepad:
- Xbox Controllers (via XInput)
- PlayStation Controllers (DualShock)
- Nintendo Switch Pro Controllers*

*Anything that identifies as a Switch Pro Controller internally should work. Joy-Cons are not supported.

You can toggle the handheld overlay by pressing (Select) + (Start) or equivalents for your gamepad!

Note: Physical gamepad support is limited to the visual handheld overlay. Virtual inputs are not available in this mode. Settings are not gamepad accessible.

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