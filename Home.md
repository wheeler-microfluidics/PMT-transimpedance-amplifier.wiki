# PMT

The new MR-Box will use [this](http://www.hamamatsu.com/resources/pdf/etd/H12056_TPMO1053E.pdf) PMT which mounts directly onto a circuit board via through-hole pins. We also want the measurement board to support [the PMTs](http://www.hamamatsu.com/resources/pdf/etd/H10720_H10721_TPMO1062E.pdf) used in the original MR-Box design (these require connection of a RG174 coax cable and several discrete wires).

* [SMA connector for the signal cable (RG174 coaxial)](https://www.digikey.ca/product-detail/en/linx-technologies-inc/CONSMA007/CONSMA007-ND/1577216)

# Digital potentiometers

We are planning to use a digital potentiometer to set the control voltage (needs to be adjustable between +0.5 to +1.1 V). We have the following pots available in the lab to test for this first version:

* [MCP41XXX - 10, 50 or 100k, SPI, 256 taps](https://www.digikey.ca/product-detail/en/microchip-technology/MCP41050-I-SN/MCP41050-I-SN-ND/362081)
* [CAT5171 - 50 or 100k, i2c, 256 taps](https://www.digikey.ca/product-detail/en/on-semiconductor/CAT5171TBI-50GT3/CAT5171TBI-50GT3OSCT-ND/5801792)