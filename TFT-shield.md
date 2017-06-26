TFT from mcufriend.com

I downloaded the adafruit LCD driver (https://github.com/adafruit/TFTLCD-Library) and graphics lib. 

Once installed I selected the graphicstest file from the examples. 

Force it be a ILI9341 as follows:

`identifier = 0x9341;`
`if(identifier == 0x9325) {`
    `Serial.println(F("Found ILI9325 LCD driver"));`
  `} else if(identifier == 0x9328) {`
    `Serial.println(F("Found ILI9328 LCD driver"));`
  `} else if(identifier == 0x7575) {`
    `Serial.println(F("Found HX8347G LCD driver"));`
  `} else if(identifier == 0x9341) {`
    `Serial.println(F("Found ILI9341 LCD driver"));`
  `} else if(identifier == 0x8357) {`
    `Serial.println(F("Found HX8357D LCD driver"));`
  `} else {`
    `Serial.print(F("Unknown LCD driver chip: "));`
    `Serial.println(identifier, HEX);`
   `}`


NOTE: I also keep the #define USE_ADAFRUIT_SHIELD_PINOUT 1 commented out.