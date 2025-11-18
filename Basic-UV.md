Here's, like, a ton of different examples of how to use the Basic UV board. It does not cover every single configuration, but man, it does cover a lot.

*A note for the pedants: I know some of the back views of the board are not 100% accurate because they show some pins in the through-holes that shouldn't be there but the point is more for the solder pad configs and I am **not** about to spend another few hours fixing minor details in these screenshots.*

# UV EPROM for U4

These examples use a UV EPROM (27C160) for the ROM chip U4. In these examples, no OEM parts are used for the CIC or mapper (MAD-1), but they may be used in lieu of the PIC12F629 or 74HCT139, respectively. 

*Note that using the MAD-1 removes the need for the following parts: D1, D2, D3, Q1, R2, R3, R4, and R5.*

Not shown here are examples using my <a href="https://github.com/MouseBiteLabs/ROM-Adapter-Boards/tree/main/29F160%20to%20UV%20EPROM">27C160 drop-in replacement board using 29F160 Flash ROMs</a>, but if you wanted to use those boards you would place them according to where the 27C160 is placed in U4 in these pictures.

## 27C160, LoROM, No RAM

![image](https://github.com/user-attachments/assets/6c66f919-adcc-4106-9c3d-6d33ac3e6e07)

![image](https://github.com/user-attachments/assets/05c1093c-ff07-448f-94e0-dccbc3ecbd33)

## 27C160, HiROM, No RAM

![image](https://github.com/user-attachments/assets/b3a99fa2-4626-4876-b2a8-94a0f837ea52)

![image](https://github.com/user-attachments/assets/d7995d32-2cbc-483f-a66c-604284318e21)

## 27C160, LoROM, RAM (256K or lower)

![image](https://github.com/user-attachments/assets/f9ee9e66-8e9f-48f6-a81a-8184354abfed)

![image](https://github.com/user-attachments/assets/075c2d43-1651-418e-9220-e2b6b4127d84)

## 27C160, HiROM, RAM (256K or lower)

![image](https://github.com/user-attachments/assets/000f0d28-3c70-48fc-a413-9bd8246b8da7)

![image](https://github.com/user-attachments/assets/48741e4f-2e54-477b-b0d0-05e9a8845ef1)

## 27C160, LoROM, RAM (AS6C1008)

![image](https://github.com/user-attachments/assets/a860465f-861e-473d-8936-8edc12032b37)

![image](https://github.com/user-attachments/assets/7212b752-7f54-4cdc-996a-ca523bd1b6f9)

## 27C160, HiROM, RAM (AS6C1008)

![image](https://github.com/user-attachments/assets/5b770b39-7d7a-4890-a7e0-e49e6cb37f1c)

![image](https://github.com/user-attachments/assets/b34c76d4-4926-4791-989c-7585ee1abf56)

# 29F160 Adapter for U4

Ok, I lied, here's two examples of the board with the <a href="https://github.com/MouseBiteLabs/ROM-Adapter-Boards/tree/main/29F160%20to%20UV%20EPROM">27C160 drop-in replacement board using 29F160 Flash ROMs</a>.

## 29F160 Adapter, LoROM, RAM (256K or lower)

![image](https://github.com/user-attachments/assets/d1ca9f3d-e805-4286-bb2d-f77e4cdee7fb)

![image](https://github.com/user-attachments/assets/99ba4fd9-3c85-4cd4-8af4-eea9af9917db)

## 29F160 Adapter, HiROM, RAM (256K or lower)

![image](https://github.com/user-attachments/assets/7e3c0f47-3086-4213-a6c6-115b5d29d763)

![image](https://github.com/user-attachments/assets/0b98ffac-a68a-45b6-8020-9f39b139a600)

# UV EPROM for U3

These examples use a UV EPROM (27C801) for the ROM chip U3. In these examples, no OEM parts are used for the CIC or mapper (MAD-1), but they may be used in lieu of the PIC12F629 or 74HCT139, respectively.

*Note that using the MAD-1 removes the need for the following parts: D1, D2, D3, Q1, R2, R3, R4, and R5.*

## 27C801, LoROM, No RAM

![image](https://github.com/user-attachments/assets/6a260592-f411-448e-9fef-cec5c26b823a)

![image](https://github.com/user-attachments/assets/7e14bad3-91d2-4524-95a5-16485eb9c044)

## 27C801, HiROM, No RAM

![image](https://github.com/user-attachments/assets/3feb269f-6012-4508-8db8-fc591fda0fab)

![image](https://github.com/user-attachments/assets/1b801096-4e15-4f74-b28c-1d9fe4623061)

## 27C801, LoROM, RAM (256K or lower)

![image](https://github.com/user-attachments/assets/84f46635-7f27-4e64-81d3-e8cd0ac57b99)

![image](https://github.com/user-attachments/assets/3cf275f3-04f6-4d6f-b2cc-4d06831209f7)

## 27C801, HiROM, RAM (256K or lower)

![image](https://github.com/user-attachments/assets/d123a9ab-4f07-4733-93df-4a89021a4c46)

![image](https://github.com/user-attachments/assets/2efafcd7-0246-40c7-8158-df161c6724bd)

## 27C801, LoROM, RAM (AS6C1008)

![image](https://github.com/user-attachments/assets/4c242c2b-36a6-43b5-9904-4473cfdbfde1)

![image](https://github.com/user-attachments/assets/951adabc-358f-4789-94e6-4cb42bbc378e)

## 27C801, HiROM, RAM (AS6C1008)

![image](https://github.com/user-attachments/assets/93895b86-4f87-40ca-a0f2-ee17825eda83)

![image](https://github.com/user-attachments/assets/8c8c4d7c-b4b1-45d9-9a94-73caabfc6851)

# Original SNES Board Replacements

These are examples of OEM SNES boards you can replace via part transfer.

Not shown here are examples using my <a href="https://github.com/MouseBiteLabs/ROM-Adapter-Boards/tree/main/SNES%20to%20TSOP">SNES Mask ROM drop-in replacement board using 29F016/033</a>, but if you wanted to use those boards you would place them according to where the ROM chip is placed in U3 in these pictures.

## Replacement for SHVC-1A0N

![image](https://github.com/user-attachments/assets/4adbd63c-a5c6-42b7-9a68-9f13feca891d)

![image](https://github.com/user-attachments/assets/45c6731d-f103-42b4-8c20-23ec8a895ab1)

## Replacement for SHVC-1J0N

![image](https://github.com/user-attachments/assets/c284df3e-c80b-4d52-9762-033e706bfcbf)

![image](https://github.com/user-attachments/assets/d809306d-ad17-4363-b3bf-743ebf0ee9f4)

## Replacement for SHVC-1AxB

![image](https://github.com/user-attachments/assets/bce26b9f-fa4c-44c3-8d8a-5220f9f5a899)

![image](https://github.com/user-attachments/assets/e6683500-8b91-49aa-881b-6ad5d76696b7)

## Replacement for SHVC-1AxM

![image](https://github.com/user-attachments/assets/b12bd659-5cb3-4dae-99e1-94a03b5a7667)

![image](https://github.com/user-attachments/assets/222cf51b-d63a-48ac-afcd-eea931e85510)

## Replacement for SHVC-1JxB

![image](https://github.com/user-attachments/assets/4ec609e8-88fa-48b5-bd19-fcf4155420b2)

![image](https://github.com/user-attachments/assets/8d4b0831-ee8e-46b0-ab35-155bba0be9de)

## Replacement for SHVC-1JxM

![image](https://github.com/user-attachments/assets/32f91b53-f329-4b8d-9cd3-caf0fe3a919e)

![image](https://github.com/user-attachments/assets/a340bd74-ffc6-4b07-a5a0-632100e11a96)