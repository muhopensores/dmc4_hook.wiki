# Hotkeys

## Edit Hotkeys

The trainer uses Virtual-Key Codes. If you want to change a hotkey to for example F1, first find it here: https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes

VK_F1 = 0x70. Convert 0x70 to int using: https://www.rapidtables.com/convert/number/hex-to-decimal.html

0x70 = 112. I find `inf_hp_hotkey` in `dmc4_hook.cfg` (default location is `C:\Program Files (x86)\Steam\steamapps\common\Devil May Cry 4`) and set it to `inf_hp_hotkey=112`.