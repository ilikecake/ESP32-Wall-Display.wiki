By default, the device will display the remote sensor readings on the display for a set amount of time and then blank the display to conserve the OLED display. If you set up the '_DisplayShouldBeOn' function, whenever that function returns true, the display will stay on.

# Buttons

When the display is blanked, pressing either button will wake the display and show the remote sensor readings.

When the display is on:
* The top button will switch the display to show the remote sensor reading.
* The bottom button will toggle between showing the local sensor readings from the BME280 sensor and showing a status screen with device info.

There is a small hole below the two buttons that provides access to the reset button of the device. Stick a paperclip or other thin object in here to hard reset the device.



# Home Assistant Interface