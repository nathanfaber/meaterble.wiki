There are 8 bytes available for read on the probe at service 2 characteristics 1.

Data format:


| Byte 1  | Byte 2 | Byte 3  | Byte 4 | Byte 5  | Byte 6 | Byte 7 | Byte 8 |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Tip accum  | Tip count  | Ambient accum  | Ambient count  | Unknown | Unknown | Unkown | Uknown |

The raw value can be calculated as accum+count*255. The accumulator will reach 255 and then roll over to the count.