There are a handful of ways to program the PIC12F629 with the SuperCIC code. The way I program them is with the T48 Programmer (the updated version of the TL866). There are no adapters needed if you use the DIP package. I bought a ton of these a while back for the ease of programming, so that's the version I use.

# Obtaining the Code

The code can be located at the Project SD2SNES blog: https://sd2snes.de/blog/cool-stuff/supercic

For programming the PIC12F629, use the "supercic-key_p12f629.hex" file in the zip folder you download from the site.

# Programming the PIC

It's pretty straightforward to program the chip. Choose the PIC12F629 for the IC, load up the file using the "Load" button, put the chip in the socket in the correct orientation, and hit the "Prog." button.

![image](https://github.com/user-attachments/assets/562f00d6-7784-4056-8194-3910ccdef7f7)

Afterwards, you should get a screen that looks like this:

![image](https://github.com/user-attachments/assets/fd80475d-12c8-4ef4-88eb-b635b469a63a)

If you get no errors, you have successfully programmed the chip with the SuperCIC code.

# Accessing the Pins of the PIC

Here's a quick diagram of where all the pins of the PIC are located if you intend to program the chip on-board.

![image](https://github.com/user-attachments/assets/5aedb92d-a793-435d-b509-a415455a023d)
