# PMT

The new MR-Box will use [this PMT](http://www.hamamatsu.com/resources/pdf/etd/H12056_TPMO1053E.pdf) which mounts directly onto a circuit board via through-hole pins. We also want the measurement board to support [the PMTs used in the original MR-Box design](http://www.hamamatsu.com/resources/pdf/etd/H10720_H10721_TPMO1062E.pdf) (these require connection of a RG174 coax cable and several discrete wires).

* [SMA connector for the signal cable (RG174 coaxial)](https://www.digikey.ca/product-detail/en/linx-technologies-inc/CONSMA007/CONSMA007-ND/1577216)

# Digital potentiometers

We are planning to use a digital potentiometer to set the control voltage (needs to be adjustable between +0.5 to +1.1 V). We have the following pots available in the lab to test for this first version:

* [MCP41XXX - 10, 50 or 100k, SPI, 256 taps](https://www.digikey.ca/product-detail/en/microchip-technology/MCP41050-I-SN/MCP41050-I-SN-ND/362081)
* [CAT5171 - 50 or 100k, i2c, 256 taps](https://www.digikey.ca/product-detail/en/on-semiconductor/CAT5171TBI-50GT3/CAT5171TBI-50GT3OSCT-ND/5801792)

# ADC

The DStat uses a high-performance, 24-bit ADC ([ADS1255](https://www.digikey.ca/product-detail/en/texas-instruments/ADS1255IDBR/296-25897-1-ND/2254773)). This chip costs ~$20 and is probably overkill for this application. For the first version, we are going to try using the Teensy's differential ADC (A10 and A11) and will also add an [LTC2460](https://www.digikey.ca/product-detail/en/linear-technology/LTC2460IMS-PBF/LTC2460IMS-PBF-ND/2074426) (16-bit, SPI, single-ended) ADC.