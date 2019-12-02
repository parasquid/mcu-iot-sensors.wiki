
## nRF52832

Use with Arduino IDE: https://github.com/sandeepmistry/arduino-nRF5

* https://sandeepmistry.github.io/arduino-nRF5/package_nRF5_boards_index.json

### E73-2G4M04S1B

* Get the [bare module](https://psqd.pw/ebyte-bare) from AliExpress
* Get the [breakout board](https://psqd.pw/ebyte-breakout) (easier to prototype with) from AliExpress

![](https://user-images.githubusercontent.com/185592/69842650-fe5f1b80-129e-11ea-80a0-59dda067ecd3.png)

(not labeled)
36	P0.21	Input/Output/RST

* http://www.ebyte.com/en/product-view-news.aspx?id=243
* http://www.ebyte.com/en/downpdf.aspx?id=243 (manual)

The bare module has no LEDs and it is difficult to find out if the board is actually powered. The easiest way to know si to use a BT5.0 enabled phone and scan for bluetooth devices. The bare module advertises itself as **Ebyte_UART** and you can use one of the Nordic nRF tools (you can get them from the playstore or app store)
like nRF Connect to see if the board responds.

The breakout board advertises itself as **Nordic_UART** and has LEDs three LEDs: one to indicate power, and two user LEDs.

#### Removing Access Port (Flash) Protection using Raspberry Pi

* https://medium.com/@ly.lee/coding-nrf52-with-rust-and-apache-mynewt-on-visual-studio-code-9521bcba6004#1285
* See also https://github.com/lupyuen/stm32bluepill-mynewt-sensor/blob/nrf52/scripts/nrf52/swd-pi.ocd

### Flashing with ST-LinkV2

* https://stlinkv2-nina-b112.blogspot.com/2019/07/programando-nina-b112-com-st-link-v2-o.html?m=1

### Flashing with the Pi

* http://forum.espruino.com/conversations/335722/