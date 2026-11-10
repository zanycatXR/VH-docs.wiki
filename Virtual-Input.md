Virtual input (also known as simulated input, input simulation or input emulation) is what allows Virtual Handheld (VH) users to use their VR Controllers to play non-VR games.

<img width="800" height="450" alt="VH Input Simulation infographic" src="https://github.com/user-attachments/assets/c1c64d73-0818-43f2-bfa2-fcdbbaac42f4" /><br>

Unlike physical input, which are from the "real hardware" devices themselves, _virtual input_ simulates (or emulates) the input of another device. This is important for VH, as non-VR games are generally not designed with VR controllers in mind.

VH supports the following virtual input devices:
- [Keyboard](#keyboard)
- Mouse
- Gamepad (ViGEm Bus driver required)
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


(this page is WIP)