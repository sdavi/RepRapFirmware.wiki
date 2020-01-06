All board.txt options for the firmware can be seen, along with their assigned values, by running M122 P200.

Board.txt uses the following type definitions:

* PinType - Pin in the format of port.pin (i.e. 1.22)
* BoolType - true or false
* StringType - Alpha Numeric String limited to 20 characters.
* Uint8Type, Uint16Type, Uint32Type - Unsigned integer types.
* FloatType - Float types.

Arrays - Arrays of supported types must be enclosed in curly braces {} and separated by commas (i.e. {1.22, 1.23}). Note currently only PinType are supported in Arrays.

Comments can be defined with // or # (comments are not supported inside arrays).

Each line in board.txt should be less than 120 characters.

Each config entry must be all on a single line.


# Options Common in RRF2 and RRF3

* `leds.diagnostic` (_PinType_) - pin (LED) that flashes to indicate the main loop is running. 

* `lpc.internalSDCard.spiFrequencyHz` (_Uint32Type_) - Maximum frequency to use for the SDCard.

* `stepper.enablePins` (_Array of PinType_) maximum of 5 entries.
* `stepper.stepPins` (_Array of PinType_) maximum of 5 entries.
* `stepper.directionPins` (_Array of PinType_) maximum of 5 entries.
* `stepper.hasDriverCurrentControl` (_BoolType_) - set to true if board has digipots to control current for stepper drivers
* `stepper.digipotFactor` (_FloatType_) - if the above is true, this is the factor used for setting the digipots.

* `heat.tempSensePins` (_Array of PinType_) - Thermistor analog to digital pins. In RRF2 the order must be Bed, E0 and E1.
* `heat.spiTempSensorCSPins` (_Array of PinType_) - Chip Select pins of the SPI temperature sensors. SPI must be connected to SSP0.
    
* `atxPowerPin` (_PinType_) - Pin to turn on or off ATX power supply.
* `atxPowerPinInverted` (_BoolType_) - Invert the ATX on/off signal if required.
    
* `externalSDCard.csPin` (_PinType_) - Chip Select pin for External SDCard
* `externalSDCard.cardDetectPin` (_PinType_) - Card Detect pin for External SDCard
* `lpc.externalSDCard.spiFrequencyHz` (_Uint32Type_) - Maximum frequency to use for the SDCard. 
* `lpc.externalSDCard.spiChannel` (_Uint8Type_) - SPI channel external SDCard is connected to. 0=SSP0, 1=SSP1, 2=Software SPI (requires `lpc.softwareSPI.pins` below to also be set).

* `lcd.lcdCSPin` (_PinType_) - LCD Chip Select pin
* `lcd.lcdBeepPin` (_PinType_) - LCD Beep Pin
* `lcd.encoderPinA` (_PinType_) - LCD Encoder A pin
* `lcd.encoderPinB` (_PinType_) - LCD Encoder B pin
* `lcd.encoderPinSw` (_PinType_) - LCD encoder click pin
* `lcd.lcdDCPin` (_PinType_) - 
* `lcd.panelButtonPin` (_PinType_) - 
* `lcd.spiChannel` (_Uint8Type_) - SPI channel LCD is connected to. 0=SSP0, 1=SSP1, 2=Software SPI (requires `lpc.softwareSPI.pins` below to also be set).
* `lpc.softwareSPI.pins` (_Array of cvPinType_) - GPIO pins to use with software SPI {SCK pin, MISO pin, MOSI pin}
    
# Options only in RRF2

* `endstop.pins` (Array of PinType) - Order must be X, Y, Z, E0, E1, E2. E0-E2 does not need to be used. 
* `zProbe.pin` (PinType) - Pin used to connect zProbe to. 
* `zProbe.modulationPin` (PinType) -

* `heat.heatOnPins` (Array of PinType) - The order must be Bed, E0 and E1.
    
* `fan.pins` (Array of PinType) - Maximum of 2 fans can be configured
* `fan.tachoPins` (Array of PinType) - Maximum of 1 tacho pin.
* `lpc.slowPWM.frequencyHz` (Uint16Type) - Frequency of the slow PWM. Default is 10Hz.
* `lpc.slowPWM.pins` (Array of PinType) - Maximum of 3 entries. These pins use a timer to generate PWM so pin does not need to be HWPWM capable.

* `lpc.fastPWM.frequencyHz` (Uint16Type) - Frequency of the fast PWM. Default is 250Hz.
* `lpc.fastPWM.pins` (Array of PinType) - Maximum of 3 entries. These pins use a timer to generate PWM so pin does not need to be HWPWM capable.
* `lpc.servoPins` (Array of PinType) - Maximum of 3 entries. Pins that will be used for servos at 50Hz. These pins use a timer to generate PWM so pin does not need to be HWPWM capable.


* `specialPinMap` (Array of PinType) - Maximum of 10 entries. Pins in this array can be referenced by the logical pin starting from 60.
* `lpc.externalInterruptPins` (Array of PinType) - Pins to be used as External Interrupts. Maximum of 3 entries. These need to be pins from Port 0 or Port 2.
    
* `lpc.uartPanelDueMode` (BoolType) - if set to true the AUX serial (UART0) is configured to work with the PanelDue display.

# Options only in RRF3

* `lpc.board` (StringType) max 20 characters. Setting board will allow RRF3 to use the pin labels on board silkscreen and also loads the defaults for steppers and digipot support.

**Only when using firmware with ESP8266WIFI compiled in.**
* `8266wifi.EspDataReadyPin` (PinType) - needs to be from either port 0 or port 2 as it requires the use of external interrupts.
* `8266wifi.LpcTfrReadyPin` PinType)
* `8266wifi.EspResetPin` (PinType)