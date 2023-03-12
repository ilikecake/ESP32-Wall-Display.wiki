This is a list of all the parts needed to make this project. Many of the smaller parts can be purchased from alternate suppliers. The links provided are where I bought the parts.

# Hardware
| Part | Description |
| --- | --- |
| [ESP32-S3 Feather](https://www.adafruit.com/product/5477)<br>In theory any feather board with wifi should work, but you will probably need to mess with the libraries to get it to work if you use something else. | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_Feather_ESP32-S3.jpg" height="100"> |
| [Feather OLED Display](https://www.adafruit.com/product/4650) | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_Feather_OLED_128x64.JPG" height="100"> |
| [Neopixel](https://www.adafruit.com/product/1312)<br>You only need one, but they come in 4 packs. | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_Neopixel.jpg" height="100"> |
| [BME280 Breakout](https://www.sparkfun.com/products/13676) | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_BME280.jpg" height="100"> |
| [Male Headers](https://www.adafruit.com/product/3002)<br>These are shorter than standard headers. | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_Feather_Male_Headers.jpg" height="100"> |
| [Female Headers](https://www.adafruit.com/product/2940)<br>These are shorter than standard headers. | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_Feather_Female_Headers.jpg" height="100"> |
| [5V, 1A Power Supply](https://www.adafruit.com/product/501)<br>Any power supply that produces 5V at 1A or more will work. You probably don't even need 1A on the power supply. | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_PSU.jpg" height="100"> |
| [USB Power Entry PCB](https://oshpark.com/shared_projects/DeTFANqL)<br>Custom PCB designed by me. | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_USB_PCB.jpg" height="100"> |
| [USB Type C Plug](https://www.digikey.com/en/products/detail/cui-devices/UJC-VP-3-SMT-TR/14310511) | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_USB_TYPE_C_Plug.jpg" height="100"> |
| [Resistors, 5.1K, 603 Size](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT5K10/1760908)<br>You need two of these. | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_5.1K_Resistor.jpg" height="50"><img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_5.1K_Resistor.jpg" height="50"> |
| [Lightpipe](https://www.digikey.com/en/products/detail/visual-communications-company-vcc/LFC012CTP/5156886) | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_Lightpipe.jpg" height="100"> |
| [Stemma QT Cable](https://www.adafruit.com/product/4399)<br>Length does not really matter, you need about 1in of wires past the connector. | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_Stemma_QT_Cable.jpg" height="100"> |
| [Wire](https://www.amazon.com/StrivedayTM-Flexible-Silicone-electronic-electrics/dp/B01KQ2JNLI/)<br> You will need various short lengths of wire. I suggest 30 gage for this. If you don't have anything lying around, you can get some at Amazon that is probably fine for ths.| <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/BOM_Wire.jpg" height="100"> |


# Fasteners
I bought these parts from McMaster-Carr. The links below are for packages of more than one, so you only need to buy one of each.
| Part | P/N | Quantity | 
| --- | --- | --- | 
| [Nut, #2-56, 3/16” Hex, CRES](https://www.mcmaster.com/91841A003/) | 91841A003 | 10 | 
| [PHMS, #2-56, 1/4” Length, CRES](https://www.mcmaster.com/91772A077/) | 91772A077 | 10 | 
| [Self Tapping Screw, #2, 3/16” Length, CRES](https://www.mcmaster.com/99461A710/) | 99461A710 | 1 | 

# Optional Parts
Delete these...
The connectors and contacts below I used to connect the device to the power supply. Feel free to use something else if you prefer.
| Part | Quantity |
| --- | --- |
| [Capacitor, 220uF, 16V](https://www.digikey.com/en/products/detail/rubycon/16ZLH220MEFCT16-3X11/3568112)<br>Size of this part is not critical. I am using 220uF, 16V because I had that lying around. If you use something different, make sure it has more than 5V rating. The physical size should be 10mm diameter or less. | 1 |
| [Thru Hole Diode](https://www.digikey.com/en/products/detail/diodes-incorporated/SB130-T/1934243)<br>Recommended so that nothing wierd happens when powering the device over USB. You can omit this component if you never plug in both the USB port and the DC power supply. Pretty much any diode that is capable of ~1A of current and >5V reverse voltage will work. | 1 |
| [Molex SL Connector, 2-pin, Female](https://www.digikey.com/en/products/detail/molex/0050579402/115029)<br>Molex P/N: 0050579402 | 1 |
| [Molex SL Connector, 2-pin, Male](https://www.digikey.com/en/products/detail/molex/0701070001/210968)<br>Molex P/N: 0701070001 | 1 |
| [Molex SL Contacts, Female](https://www.digikey.com/en/products/detail/molex/0016021124/1656203)<br>Molex P/N: 0016021124 | 2 |
| [Molex SL Contacts, Male](https://www.digikey.com/en/products/detail/molex/0016020115/171959)<br>Molex P/N: 0016020115 | 2 |