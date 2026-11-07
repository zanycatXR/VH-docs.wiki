This page details what PC/VR hardware that Virtual Handheld is compatible with.

# System Requirements

These are the minimum and recommended PC system requirements needed to have a good experience playing games on Virtual Handheld.

These requirements can also be found on Virtual Handheld's [itch.io](https://zanycatxr.itch.io/vh) and [Steam](https://store.steampowered.com/app/2622140/Virtual_Handheld_Play_NonVR_Games_in_VR/) store pages.

> [!NOTE]
> While the VH app may run on a machine with lower specs than these, the experience may be very poor.
> 
> Running VH a lower-spec machine is not recommended or supported.

<strong>Minimum:</strong>
<ul><li>Requires a 64-bit processor and operating system
</li><li><strong>OS:</strong> Windows 10
</li><li><strong>Processor:</strong> AMD Ryzen 5 CPU or better, or equivalent
</li><li><strong>Memory:</strong> 24 GB RAM
</li><li><strong>Graphics:</strong> 8 GB VRAM
</li><li><strong>DirectX:</strong> Version 11
</li><li><strong>Storage:</strong> 1 GB available space
</li><li><strong>VR Support:</strong> SteamVR, HTC Vive (wands) / Meta (Oculus) Touch / Valve Index / Windows Mixed Reality / HP (Reverb G2) Motion controllers
</li><li><strong>Additional Notes:</strong> UNSUPPORTED: Linux (any distro), Android (standalone), OpenXR, Steam Frame (standalone or streaming)</li></ul>							</ul>
<strong>Recommended:</strong>
<ul><li>Requires a 64-bit processor and operating system
</li><li><strong>Memory:</strong> 32 GB RAM
</li><li><strong>Graphics:</strong> 12 GB VRAM</li></ul> </ul>
<p></p>

# VR Hardware

A SteamVR compatible VR headset and controllers are required. Standalone VR headsets require a PCVR connection.

## VR Controllers

The VH input system is designed to get the most out of your VR controllers.
VH will automatically detect when a new VR controller is connected and switch to using that controller's input layout.

When only one VR controller is connected, one-handed layouts will be used.
If `VH Settings > Tracking > Track Handheld To` is set to `Auto-Detected` while in one-handed mode, then the handheld overlay will be tracked to that one hand.

When two different VR controller types are assigned to different hands, a "Mixed" layout will be used.
The `VH Settings > Bindings` menu will show the unique input layout for each hand.
However, Quick Presets are not available for Mixed layouts, so bindings will need to be set manually.

### Input Layout

Below are the supported VR controller types and inputs (roughly in order of physical layout):

| Input           | Vive     | Oculus         | Index            | WinMR(G1)  | WinMR(G2)                        |
|-----------------|----------|----------------|------------------|------------|----------------------------------|
| Trigger         | ✔️*      | ✔️*            | ✔️*              | ✔️*        | ✔️*                              |
| Secondary       |          | ✔️(Y/B)        | ✔️(B)            |            | ✔️(Y/B)                          |
| Primary         |          | ✔️(X/A)        | ✔️(A)            |            | ✔️(X/A)                          |
| Menu/System     | ✔️(Menu) | [Reserved]     | ✔️(System Touch) | ✔️(Menu)   | Left: ✔️(Menu) Right: [Reserved] |
| Grip            | ✔️       | ✔️*            | ✔️* (Force)      | ✔️         | ✔️*                              |
| Stick Click     |          | ✔️             | ✔️               | [Reserved] | ✔️                               |
| Stick Up        |          | ✔️*            | ✔️*              | ✔️*        | ✔️*                              |
| Stick Down      |          | ✔️*            | ✔️*              | ✔️*        | ✔️*                              |
| Stick Left      |          | ✔️*            | ✔️*              | ✔️*        | ✔️*                              |
| Stick Right     |          | ✔️*            | ✔️*              | ✔️*        | ✔️*                              |
| Trackpad Press  | ✔️       | ✔️(Thumbrest)† | ✔️* (Force)      | ✔️         |                                  |
| Trackpad Up     | ✔️*      |                | ✔️*              | ✔️*        |                                  |
| Trackpad Down   | ✔️*      |                | ✔️*              | ✔️*        |                                  |
| Trackpad Left   | ✔️*      |                | ✔️*              | ✔️*        |                                  |
| Trackpad Right  | ✔️*      |                | ✔️*              | ✔️*        |                                  |
| Trackpad Center | ✔️       |                | ✔️               | ✔️         |                                  |

*Has analog component

†This input is not available on Quest 1/Rift S controllers

`[Reserved]` inputs are saved for VR system functions, such as toggling the dashboard menus.

> [!IMPORTANT]
> Other VR controller types, such as PICO VR or PSVR2 Sense Controllers may work via SteamVR auto-remapping. However, these configurations have not been tested by the developer and are not fully supported.
> 
> Please see the [Not Supported](#not-supported) section for known incompatible hardware and software configurations.

> [!NOTE]
> Patch [vh0.9.4](https://store.steampowered.com/news/app/2622140/view/668381409493123265) fixes auto-remapping for controllers that use VIVE Cosmos bindings, including XR Elite and Focus Vision when connected via VIVE Hub.

# Gamepads

Virtual Handheld supports a **Physical Input** mode that allows you to use a real gamepad instead of a virtual one to play non-VR games.

If you haven't connected a virtual gamepad yet (see Bindings menu) then you can enable Physical Input mode by pressing any button on a supported gamepad.

You can toggle the handheld overlay by pressing (Select) + (Start) or equivalents for your gamepad.

> [!NOTE]
> Physical gamepad support is limited to the visual handheld overlay. Virtual inputs are not available in this mode. Settings are not gamepad accessible.

### Supported Physical Gamepads
* Xbox Controllers (via XInput)

* PlayStation Controllers (DualShock)

* Nintendo Switch Pro Controllers*

    *Anything that identifies as a Switch Pro Controller internally should work. Joy-Cons are not supported.

# Not Supported

Some hardware or software configurations can be incompatible with Virtual Handheld for various reasons.

### Steam Frame

Due to substantial difference in the hardware and software, as well as lack of hardware availability for testing and debugging, Valve's Steam Frame is officially not supported for either standalone or streaming.

### Linux

Virtual Handheld does not support any version of Linux due to using incompatible Windows-specific APIs for graphics capture and virtual input.