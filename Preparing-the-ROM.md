Follow these steps to prepare your ROM file. As an example, I will be dumping my Japanese copy of Tales of Phantasia using my OSCR, applying an English translation patch to it, and flashing it to a SNES Advanced Flash cartridge.

I will be using the <a href="https://www.romhacking.net/utilities/1638/">Advanced SNES ROM Utility</a> to do the main preparation of the ROM file.

# Step 1: Patching (if Required)

Apply any patches you might need for your game - like translations, QOL improvements, or custom content. There are plenty of ways to do this, and your patch should probably have instructions on how to apply them. The Advanced SNES ROM Utility has a patching option, though you still may run into patches that require different programs to apply. (It did not want to patch my Tales of Phantasia ROM, so I had to use <a href="https://www.romhacking.net/utilities/240/">Lunar IPS</a>).

Patching ROMs can be finicky; many require specific steps to be followed. Make sure you follow the provided steps *exactly*.

# Step 2: Remove the Header (if Required)

Use the ROM Utility to remove the header from your ROM file. Some ROMs will already be header-less, like if you dump it using the OSCR, so this step might not apply to you.

## Example Screenshot

![image](https://github.com/user-attachments/assets/aefc296f-e031-4390-a166-df849fe9dcc5)

# Step 2: Testing in Emulator

You should test your ROM in an emulator, especially if you patched it. I recommend <a href="https://github.com/higan-emu/higan">higan</a> as it attempts to emulate the original SNES hardware as closely as possible, so it's better at catching errors. Read the User Guide, because it's a bit obtuse at first, but the guide is super helpful.

