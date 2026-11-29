Here are some commonly asked questions regarding Virtual Handheld:

# What is Virtual Handheld?

Virtual Handheld (or VH) is a [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) overlay app that helps you play non-VR games in VR!

VH can convert VR controller input into input that non-VR games can understand, including keyboard, mouse, and gamepad simulation. It also creates a virtual screen that duplicates your desktop and overlays it on top of other VR apps, allowing you to play virtually any game, virtually anywhere in VR!

# Can I play X game with this?

Virtually any game that you can run on your PC should technically work.
However, some games (such as those with anti-cheat, require administrator privileges, or use incompatible input types) may not be compatible.
Note that some games may not be playable for performance reasons.

# What games are recommended?

Generally, games with low performance cost such as retro, 2D and low-poly games work best! Games with intense graphics and competitive online games are not recommended.

> [!IMPORTANT]
> Do not use VH with games that have anti-cheat, as the virtual inputs may be misinterpreted as being from cheat software.

> [!NOTE]
> Games that use anti-tamper DRM (such as Denuvo) are known to run poorly.

# Does this work with emulators?

Yes, as long as your emulator's controller inputs are properly configured to match the bindings you have set in the Virtual Handheld Settings.

> [!NOTE]
> You may need to change your emulator's settings for performance. Some emulators or games may not be optimized enough to run well with VR.

# Can others see what I am playing?

Short answer: no. Your overlays are local to your machine. Other users can't see them.

# How do I share my screen to others in VR?

It's complicated. This isn't really a feature of VH, but there are ways to do it.

It requires an external livestream program (such as [OBS](https://obsproject.com/)) and a server to stream to (e.g. an unlisted YouTube stream if you want free, or [VRCDN](https://vrcdn.live/) if you want low-latency). The world also need to have a video player that supports streaming.

> [!IMPORTANT]
> You must follow the Terms of Service (ToS) and guidelines of both the VR application and whatever livestreaming service you use!
> The developer of Virtual Handheld is not responsible for damages caused by the use or misuse of third party software or services.

# How do I capture/record/stream the overlay?

In order to capture your VR overlays with other applications (Discord, OBS, etc.), you must enable the _VR View_ in SteamVR.

Go to the _SteamVR Status_ window on your desktop. Click the menu button (3 horizontal lines) in the top-left corner. From the menu, click "Display VR View". From there a window will appear on your desktop that will display your VR view as it is rendered to your headset. You can capture this window using external software to record, stream and share your Virtual Handheld gameplay!

> [!CAUTION]
> This will also show your dashboard overlays as well as other 3rd party overlays you have.
> Be careful when streaming to not accidentally share anything sensitive that you don't want others seeing!

> [!NOTE]
> Streaming the VR View window directly on Discord will not stream any audio.
> If you want to stream your VR View with audio, you must share your entire desktop instead.
> You may want to use an extra monitor to display your VR View for the purpose of streaming.

# Is that a custom(izable) avatar?

There are no avatars included with the Virtual Handheld application.
There are no hand or controller models either.
In fact, VH has no system for importing or rendering 3D models of it's own.
The handheld overlays are meant to be composited over the scene/background VR game or app of your choice.
These games and apps include but are not limited to:
* [The Lab](https://store.steampowered.com/app/450390/The_Lab/)
* [Bigscreen Beta](https://store.steampowered.com/app/457550/Bigscreen_Beta/)
* [VRChat](https://store.steampowered.com/app/438100/VRChat/)
* [ChilloutVR](https://store.steampowered.com/app/661130/ChilloutVR/)

Any avatar you use will work, but the handheld overlays will still only be visible to you.
If you would like an avatar prop that other users can see, you will need an avatar with a compatible handheld prop installed on it.
Please see [this page](https://github.com/zanycatXR/VH-docs/wiki/OSC-Reference-Guide#vrchat-set-up) for information about setting up the handheld prop with your VRChat avatar.
(Note that this is not necessary for playing games and is for aesthetic purposes only!)

# Do I need to put VH on my avatar?

No, but there is an [avatar prop](https://github.com/zanycatXR/VH-docs/wiki/OSC-Reference-Guide#avatar-props) that you can add that is controlled via [OSC](https://github.com/zanycatXR/VH-docs/wiki/OSC-Reference-Guide) and supports video player duplication (if the world supports it)!

# What is the ViGEm Bus Driver?

The [ViGEm Bus Driver](https://github.com/nefarius/ViGEmBus) is required for emulating virtual gamepads in Windows.
Without it, VH can simulate only keyboard and mouse input.

It is highly recommended to run this installer first before you run VH. Please see the [First Startup Guide](https://github.com/zanycatXR/VH-docs/wiki/First-Startup-Guide) for detailed instructions on how to set up Virtual Handheld for the first time.

# How do I fix this issue?

Please see the [Troubleshooting](https://github.com/zanycatXR/VH-docs/wiki/Troubleshooting) page for diagnosing common issues when using VH.