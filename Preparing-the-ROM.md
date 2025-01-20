Follow these steps to prepare your ROM file. As an example, I will be dumping my Japanese copy of Tales of Phantasia using my OSCR, applying an English translation patch to it, and flashing it to a SNES Advanced Flash cartridge.

I will be using the <a href="https://www.romhacking.net/utilities/1638/">Advanced SNES ROM Utility</a> to do the main preparation of the ROM file.

# Step 1: Patching (if Required)

Apply any patches you might need for your game - like translations, QOL improvements, or custom content. There are plenty of ways to do this, and your patch should probably have instructions on how to apply them. The Advanced SNES ROM Utility has a patching option, though you still may run into patches that require different programs to apply. (It did not want to patch my Tales of Phantasia ROM, so I had to use <a href="https://www.romhacking.net/utilities/240/">Lunar IPS</a>)

Patching ROMs can be finicky; many require specific steps to be followed. Make sure you follow the provided steps *exactly*.

# Step 2: Remove the Header (if Required)

Use the ROM Utility to remove the header from your ROM file. Some ROMs will already be header-less, like if you dump it using the OSCR, so this step might not apply to you.

## Example Screenshot

Here's a screenshot of the Utility with my patched ROM after I removed the header loaded in. "Remove Header" button boxed in red. If you cannot click it, your ROM does not have a header.

![image](https://github.com/user-attachments/assets/cb6a91bf-7744-4fa7-befa-10e3f6683ea0)

# Step 3: Verifying the ROM Characteristics

Check out the screenshot above from the ROM Utility. Note the information boxed in green: the Map Mode, the File Size, and the SRAM Size. You just need to make sure that these game characteristics are supported by the board type you are using.

For my example, I'm using the <a href="https://github.com/MouseBiteLabs/Super-Nintendo-Cartridges/tree/main/Advanced%20Flash">Advanced Flash</a> cartridge, which fully supports the mapping and ROM/RAM sizes.

# Step 4: Testing in Emulator

You should test your ROM in an emulator, especially if you patched it. I recommend <a href="https://github.com/higan-emu/higan">higan</a> as it attempts to emulate the original SNES hardware as closely as possible, so it's better at catching errors. Read the User Guide, because it's a bit obtuse at first, but the guide is super helpful.

Some emulators want the ROM to have a correct checksum, but a SNES console won't care. If you patched a ROM, you might have an incorrect checksum. If that's the case, and you have issues with the emulator, you can use the ROM Utility's "Fix Checksum" feature (boxed in yellow above).

# Step 5: Split the ROM (if Required)

You *ONLY* need to do this if your game is larger than 16 Mbit (2 MByte) and are programming M29F160 EEPROMs separately to solder onto your cartridge PCB. If you are using the OSCR to program your game, you **DO NOT** need to do this.

All you need to do is use the "Split ROM" function boxed in purple in the above screenshot. You will get pop ups with the ROM segments and their names, which you can use with your programmer to load onto the chips.

# Next Steps

Use the sidebar to navigate to the other sections for programming with your prepared ROM, or use these links:

[[Using the OSCR (Flash Boards)]]                                   

[[Using the SNESxFlasher (Flash Boards)]]

[[Using the T48 (Flash Boards)]]    

[[Programming UV EPROMs]]   