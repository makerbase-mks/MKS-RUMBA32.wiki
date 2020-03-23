# Problem Description
- First of all, we are very sorry that this problem is caused by a hardware design flaw. Therefore, when you use TMC2130/TMC5160 or other SPI interface driver, "TMC CONNECTION ERROR" error will appear. This FAQ applies to MKS RUMBA32 and Aus3D Rumba32.
- Sencod, RUMBA32 TMC2130 and TMC5160 pin map
![TMC_SPI_INTERFACE](https://github.com/makerbase-mks/MKS-RUMBA32/blob/master/hardware/Image/FAQ/TMC_SPI_INTERFACE.png)
![TMC2130_SPI](https://github.com/makerbase-mks/MKS-RUMBA32/blob/master/hardware/Image/FAQ/TMC2130_SPI.png)
![TMC5160_SPI](https://github.com/makerbase-mks/MKS-RUMBA32/blob/master/hardware/Image/FAQ/TMC5160_SPI.png)

# How to resolve "TMC CONNECTION ERROR"?
- Connect it on the board
![RUMBA32_CONNECT](https://github.com/makerbase-mks/MKS-RUMBA32/blob/master/hardware/Image/FAQ/RUMBA32_CONNECT.png)
- Of course, you can refer ogsv's issues. He has solved the problem, thanks a lot for his feedback : https://github.com/makerbase-mks/MKS-RUMBA32/issues/2