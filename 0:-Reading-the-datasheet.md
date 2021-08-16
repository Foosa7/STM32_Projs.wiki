# We read the datasheet

# Important points
1.  I2C bus Interface 
2. 400kHz f/s Mode Support
3. Modes
> Measurement 
* One time measurement
* Continuous measurement 
> Resolution: H-Resolution Mode recommended

| Resoultion         | Intensity |  Duration   |
|--------------------|:---------:|------------:|
| H-resolution Mode2 | 0.5 lx    | Typ. 120ms. | 
| H-Resolution Mode  | 1 lx.     | Typ. 120ms. |  
| L-Resolution Mode  | 4 lx.     | Typ. 16ms.  | 

> Understand the sequence 
* Start > Device Address > 0 > ACK > Command > ACK > Stop
* Start > Device Address > 1 > ACK > High bit [15:8] > ACK > Low bit [7:0] > ACK > Stop

> Getting raw data
* How to calculate when the data High Byte is "10000011" and Low Byte is "10010000"
 (2^15 + 2^9 + 2^8 + 2^7 + 2^4) / 1.2 = 28067 [ lx ] 
