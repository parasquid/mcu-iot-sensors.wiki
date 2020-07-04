* https://iosoft.blog/2019/01/28/raspberry-pi-openocd/
* http://openocd.org/doc/html/Flash-Commands.html#index-nrf5
* http://hfdb.io/cpumcus/nordic-semi/nrf52832.html

With the Segger J-Link (also see https://medium.com/@urish/back-from-the-dead-how-i-revived-a-fried-espruino-board-cf70bdb008e8):
`openocd -d2 -f interface/jlink.cfg -c "transport select swd" -f target/nrf52.cfg -c "init; halt; nrf5 mass_erase; program  bootloader_espruino_1v99.261_pixljs.hex; reset; exit"`
