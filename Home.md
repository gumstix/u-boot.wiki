Welcome to the u-boot wiki!
## U-Boot

### Getting U-Boot
Currently the source in this repository is outdated. However, Gumstix U-Boot is up-streamed regularly. So please clone from the official U-Boot repository like below:

```
git clone git://www.denx.de/git/u-boot.git u-boot 
``` 

### Compile U-Boot
Following steps will let you manually compile U-Boot. 

First you have to set the configuration for your Gumstix board:

For Overo
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- omap3_overo_config
```

For Duovero
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- duovero_config
```

For Pepper

```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- pepper_config
```

Now we can build the u-boot and MLO binaries

``` 
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- all -j4
```

### U-Boot Commands 

The following was tested on u-boot 2013-10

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
Unless you save the environment variables, the next time you boot your changes will have disappeared.

To get DVI/HDMI screen working on Duovero,  use uEnv.txt (Duovero doesn't have NAND to save the environment variables): 
```
   mmcboot=echo Booting from mmc (uEnv.txt configuration) ...; run mmcargs; bootm ${loadaddr}
   loaduimagefat=fatload mmc ${mmcdev} ${loadaddr} uImage
   uenvcmd=run loaduimagefat; run mmcboot
```

### Default U-Boot Environment Variable Values
You can find the default values of U-Boot environment variables in the header file of the board: 

- [Overo U-Boot 2015-04](https://github.com/gumstix/u-boot/blob/v2015.04/include/configs/omap3_overo.h#L97-L159)
- [DuoVero U-Boot 2015-04](https://github.com/gumstix/u-boot/blob/v2015.04/include/configs/ti_omap4_common.h#L85-L131)
- [Pepper U-Boot 2015-04](https://github.com/gumstix/u-boot/blob/v2015.04/include/configs/pepper.h#L33-L62)