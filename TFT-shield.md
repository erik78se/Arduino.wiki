TFT from mcufriend.com

I downloaded the adafruit LCD driver (https://github.com/adafruit/TFTLCD-Library) and graphics lib. 

Once installed I selected the graphicstest file from the examples. 

Force it be a ILI9341 as follows:

`identifier = 0x9341;`

NOTE: I also keep the #define USE_ADAFRUIT_SHIELD_PINOUT 1 commented out.