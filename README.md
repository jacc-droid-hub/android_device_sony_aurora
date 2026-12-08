# Device Tree for Xperia XZ2 Premium (aurora)
 By Sjll
The Xperia (codenamed _"aurora"_) is a smartphone from Sony Mobile.
It was released in 2018.

| Basic                   | Spec Sheet                                                                                                                     |
| -----------------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| CPU                     | Octa-core (4x2.8 GHz Kryo 385 Gold & 4x1.7 GHz Kryo 385 Silver)                                                                |
| Chipset                 | Qualcomm SDM845 Snapdragon 845                                                                                                 |
| GPU                     | Adreno 630                                                                                                                     |
| Memory                  | 6 GB RAM                                                                                                                       |
| Shipped Android Version | 8.1                                                                                                                            |
| Storage                 | 64 GB                                                                                                                  |
| Battery                 | Non-removable Li-Po 3540 mAh battery                                                                                           |
| Display                 | 5.8" 4K HDR LCD, 2160 x 3840 pixels, 16:9 ratio (~765 ppi density)                                                            |
| Camera (Back)           | Dual 19 MP (f/1.8) + 12 MP monochrome (f/1.6), gyro EIS, predictive phase detection and laser AF, LED flash, 4K HDR, 960fps |
| Camera (Front)          | 13 MP (f/2.0), gyro EIS, 1080p                                                                         |

Copyright 2018 - The LineageOS Project.



## Temporary build instructions

```
# Compiling
$ m[ake|ka] bootimage systemimage

# Installing
$ fastboot --disable-verity --disable-verification flash vbmeta stock_vbmeta.img
$ fastboot flash boot boot.img
$ fastboot flash system system.img
$ fastboot -w reboot
```

