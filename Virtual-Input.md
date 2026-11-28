Virtual input (also known as simulated input, input simulation or input emulation) is what allows Virtual Handheld (VH) users to use their VR Controllers to play non-VR games.

<img width="800" height="450" alt="VH Input Simulation infographic" src="https://github.com/user-attachments/assets/c1c64d73-0818-43f2-bfa2-fcdbbaac42f4" /><br>

Unlike physical input, which are from the "real hardware" devices themselves, _virtual input_ simulates (or emulates) the input of another device. This is important for VH, as non-VR games are generally not designed with VR controllers in mind.

VH supports the following virtual input devices:
- [Keyboard](#keyboard)
- [Mouse](#mouse)
- [Gamepad](#gamepad) (ViGEm Bus driver required)
  - Xbox 360 Controller
  - DualShock 4 (PS4 Controller)

# Keyboard

VH's virtual input system uses Window's native SendInput function to simulate keyboard key presses. This method works for most games. However, games that require elevated system privileges, or employ kernel anti-cheat may not work properly or at all.

## Supported Virtual-Key Codes

The following table shows the sets of virtual-key codes supported by the virtual input system:

| Set             | # of Keys | Section  | Notes                                         |
|-----------------|-----------|----------|-----------------------------------------------|
| US QWERTY       | 87        | Standard | See _Expanded Keyboard_ for numpad            |
| Extra Functions | 12        | Expanded | F13-F24; Not typically used by games or apps  |
| Browser         | 7         | Expanded | Used for web browser navigation               |
| Media           | 7         | Expanded | Volume and media player controls              |
| Numpad          | 17        | Expanded | Moved to Expanded Keyboard for UI compactness |

# Mouse

Just like with keyboard input, the virtual input system uses Window's native SendInput function to simulate mouse input.
This includes button clicks, 2D movement and scroll wheel. Both vertical and horizontal scrolling is supported.

| Input             | Description                                                              | # of Inputs | Analog? |
|-------------------|--------------------------------------------------------------------------|-------------|---------|
| Click             | 5 unique button clicks are supported: Left, Right, Middle, MB4 and MB5.  | 5           | No      |
| Move              | Analog mouse movement. All 4 directions can be bound as individual axes. | 4           | Yes     |
| Continuous Scroll | Repeated scroll wheel inputs to simulate analog input.                   | 4           | Yes     |
| One Shot Scroll   | Fires a single scroll wheel input at a set number of clicks.             | 4           | No      |

The speed the mouse moves is based on the `Base Mouse Speed` slider times the per axis analog modifier.
Likewise, the speed of scrolling is based on `Base Scroll Speed` times the modifier.

Slider values are saved per bindings profile.

# Gamepad

Virtual gamepad emulation requires the [ViGEm Bus driver](https://github.com/nefarius/ViGEmBus) to work. This is due to Windows lacking a native API to simulate such devices. Instructions for installing this driver can be found [here](https://github.com/zanycatXR/VH-docs/wiki/First-Startup-Guide#1-installing-the-vigem-bus-driver).

## Gamepad Type

The virtual input system supports two virtual gamepad types: Xbox 360 Controller and DualShock 4 (also known as PS4 Controller). The layout of these gamepads are similar enough that their input bindings can be used interchangeably based on the physical layout of the device. For example, `Xbox B` will automatically map to `Circle` for the DualShock 4 layout. (The only input the is not interchangeable is the `Touchpad` button, which is only available on the DualShock 4 layout and will simply do nothing when using a virtual Xbox 360 Controller.)

Choosing which gamepad type to use depends on game compatibility as well as personal preference.
The following table shows each gamepad type with it's level of compatibility.

| Gamepad Type | Compatibility                                                             |
|--------------|---------------------------------------------------------------------------|
| Xbox 360     | Compatible with most games that have controller support.                  |
| DualShock 4  | May require additional tools such as Steam Input to work with some games. |

Gamepad type can be set per bindings profile, or left as default.
The default virtual gamepad type can be changed in `VH Settings > General > Input/Output`.

## Gamepad Inputs

### Digital Buttons

The following table shows the equivalent button input bindings for each virtual gamepad type.
(Note that D-Pad directions are displayed as cardinal directions to avoid confusion with arrow keys.)

| Xbox 360      | DualShock 4 |
|---------------|-------------|
| Xbox A        | Cross       |
| Xbox B        | Circle      |
| Xbox X        | Square      |
| Xbox Y        | Triangle    |
| LB            | L1          |
| RB            | R1          |
| Back          | Share       |
| Start         | Options     |
| LStick        | LStick      |
| RStick        | RStick      |
| North         | North       |
| South         | South       |
| West          | West        |
| East          | East        |
| Guide         | PS          |
| Unused (Tpad) | Touchpad    |

### Analog Axes

In addition to button presses, both analog stick and trigger inputs are supported. Each axis is available as a separate binding, with positive and negative axes being separated. These individual axes are multiplied by the value set by the `Analog Modifier (per axis)` slider before setting the binding (note that gamepad axes can never go above 100% activation). Binding analog inputs to digital buttons will result in a full press times the analog modifier.

The following table shows the equivalent input axis bindings for each virtual gamepad type.

| Xbox 360 | DualShock 4 |
|----------|-------------|
| LT       | L2          |
| RT       | R2          |
| LS X+    | LS X+       |
| LS X-    | LS X-       |
| LS Y+    | LS Y+       |
| LS Y-    | LS Y-       |
| RS X+    | RS X+       |
| RS X-    | RS X-       |
| RS Y+    | RS Y+       |
| RS Y-    | RS Y-       |

## Gamepad-Specific Quirks

Gamepads can behave differently depending on the gamepad type and the API used by the game.

| Quirk | Xbox 360 | DualShock 4 |
|---|---|---|
| DirectInput (API) | Supported, but [with limitations](https://en.wikipedia.org/wiki/DirectInput#Xbox_360_Controller_support). | Supported, but with a different button order from Xbox controllers. Some games may require manual remapping. |
| XInput (API) | Supported. | Unsupported without external remapping tools like Steam Input. |
| D-Pad | Because the XInput API treats each direction as a separate button, it technically supports opposing simultaneous D-Pad inputs. This means holding Left+Right or Up+Down at the same time is considered valid. | API only supports 8 directions. Opposing D-Pad inputs are not valid. |
| Triggers | Combined trigger axis with DirectInput. Separate trigger axes with XInput. | Each trigger is treated as both a button and an axis by the API. Button input is activated when the trigger axis is activated by any amount greater than zero. |
| Touchpad | Non-existent. | Only the touchpad button is supported by VH. Finger position on the touchpad is not yet supported. |

## Advanced

### Simulate Thumbstick Jitter When Centered (prevents desync)

The `Simulate Thumbstick Jitter When Centered (prevents desync)` setting exists to keep gamepad input packets continuously updated even when the thumbsticks are perfectly centered.
This works by creating a tiny amount of random jitter in the center of the joystick axes.
This is to prevent the input system of some games from experiencing desync when the registered input is a packet behind.
Though this is unlikely to cause issues with many games, it can be turned off per bindings profile as needed.

(this page is WIP)