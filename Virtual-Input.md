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
| Extra Functions | 12        | Expanded | F13-F24                                       |
| Browser         | 7         | Expanded | Used for web browser navigation               |
| Media           | 7         | Expanded | Volume and media player controls              |
| Numpad          | 17        | Expanded | Moved to Expanded Keyboard for UI compactness |

(this page is WIP)