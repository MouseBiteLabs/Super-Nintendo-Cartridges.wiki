I will update these with common issues that I come across as more people build and test games.

# Issue: Red power LED on SNES does not turn on

Firstly - are you putting the cartridge in the correct way? If you are not using a shell, then make sure the side that says "THIS SIDE FACES BACK OF SNES" faces the back of the SNES. If you put the game in backwards, you will delete save data on the RAM, so be cautious.

If it's not that, then you likely have a short circuit somewhere on the cartridge. And/or, you put a part in upside down or backwards. Every part, other than resistors and capacitors, **MUST** be placed in the correct orientation.

On the Flash boards, make especially sure your ROM chips (U8, U9, U12, and U13) are in the correct orientation. It is easy to accidentally place them incorrectly, because they appear to be "upside-down" when placed properly.

# Issue: Black screen when powering the SNES on

Well, this can be pretty much anything from a misplaced or missing part, a switch in the wrong position, a misprogrammed ROM chip, or commonly a misprogrammed SuperCIC.

If you have a modern television that displays "No Signal" when the game is not on, and it *remains* "No Signal" even after the power is turned on, then the PIC12F629 might not be programmed correctly with the SuperCIC code. This is the case on my television. If the PIC is programmed correctly but the ROM is not, then the "No Signal" message goes away but the screen stays black. I also have a Retrotink 2X-Mini the SNES is plugged into - the LED will go yellow if the CIC is read properly, but will stay green if it does not. That can be another clue.

# Issue: My game won't save

Check to make sure you have the switches/jumpers in the correct position to get your game the correct amount of RAM space.

Check your coin cell battery voltage - it should read 3V or higher if it's fully charged. Sometimes, off-brand coin cell batteries will arrive nearly or completely dead. This has been the case for me in the past. I recommend only buying new parts from reputable sellers to reduce headaches.

Also check the current coming out of the battery by measuring the voltage across R1 (see the repositories for more information on how to do this).

Finally, for the UV boards, check the polarity of the NPN transistor to make sure it's in the correct way. This includes checking the datasheet for the specific part you are using.