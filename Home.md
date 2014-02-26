Welcome to the u-boot wiki!
## U-Boot

### Compile U-Boot
Following steps will let you manually compile U-Boot. 

First you have to set the configuration for your Gumstix board:

For Overo
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- omap3_overo_config
```

For Duovero
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- omap4_duovero_config
```

For Pepper

```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- am335x_pepper_config
```

Now we can build

``` 
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- all -j4
```

### U-Boot Commands

To get 4.3 inch touch screen working on Overo:
```
  setenv defaultdisplay lcd43
  setenv nandargs 'setenv bootargs console=${console} ${optargs} mpurate=${mpurate} vram=${vram} omapfb.mode=lcd43:${dvimode} omapdss.def_disp=${defaultdisplay} root=${nandroot} rootfstype=${nandrootfstype}'
  setenv mmcargs 'setenv bootargs console=${console} ${optargs} mpurate=${mpurate} vram=${vram} omapfb.mode=lcd43:${dvimode} omapdss.def_disp=${defaultdisplay} root=${mmcroot} rootfstype=${mmcrootfstype}'
  setenv dvimode 480x272MR-24@60 
```

To get DVI/HDMI screen working on Overo:
```
  setenv defaultdisplay dvi
  setenv nandargs 'setenv bootargs console=${console} ${optargs} mpurate=${mpurate} vram=${vram} omapfb.mode=dvi:${dvimode} omapdss.def_disp=${defaultdisplay} root=${nandroot} rootfstype=${nandrootfstype}'
  setenv mmcargs 'setenv bootargs console=${console} ${optargs} mpurate=${mpurate} vram=${vram} omapfb.mode=dvi:${dvimode} omapdss.def_disp=${defaultdisplay} root=${mmcroot} rootfstype=${mmcrootfstype}'
  setenv dvimode 1280x1024MR-24@60 
```

To save the environment variables you have set above, run the following: 
```
  saveenv
```

To get DVI/HDMI screen working on Duovero,  use uEnv.txt (Duovero doesn't have NAND to save the environment variables): 
```
   console=ttyO2,115200n8
   mpurate=auto
   vram=12M
   defaultdisplay=dvi
   loadaddr=0x80200000
   mmcroot=/dev/mmcblk0p2 rw
   mmcrootfstype=ext3 rootwait
   mmcargs=setenv bootargs console=${console} ${optargs} mpurate=${mpurate} vram=${vram}    omapfb.mode=dvi:${dvimode} omapdss.def_disp=${defaultdisplay} root=${mmcroot} rootfstype=${mmcrootfstype}
   mmcboot=echo Booting from mmc (uEnv.txt configuration) ...; run mmcargs; bootm ${loadaddr}
   loaduimagefat=fatload mmc ${mmcdev} ${loadaddr} uImage
   uenvcmd=run loaduimagefat; run mmcboot
```
Unless you save the environment variables, the next time you boot your changes will have disappeared.