There are currently 3 major version of the A3D format: A3D1, A3D2 and A3D3 which are supported by different version of the Alternativa3D engine. A3D1 and A3D2 are supported by the latest flash release of the Alternativa3D engine (8.32.0), whilst A3D3 is only supported by the proprietary Kotlin rewrite of Alternativa3D that is currently only used in the game Tanki Online (this version of the engine only support A3D3 and not A3D1 or A3D2).

# Alternativa protocol
The alternativa protocol is a custom binary serialisation format created by Alternativa Platforma (now Alternativa Games) to store a wide range of binary data types, it has seen use in: A3D1 3D models, A3D2 3D models and multiplayer networking.
## Research materials
- [Alternativa3D engine](https://github.com/AlternativaPlatform/Alternativa3D/)
- [A3D2 file design document]()
## Format
### Optional mask
The alternativa protocol is based around the optional mask (also called null mask), it is a data structure which allows fields to be marked as optional in the binary data stream, which allows unneeded data to be removed and ultimately reduce the total size of the data. After reading, the optional mask is interpreted as a stream of bits which can be taken as boolean values (where 1 = field is present, 0 = field is not present).

There are two types of null mask: long and short which are specified in the first byte of the nullmask.
#### Short null mask
```
0LL00000 [null mask data bytes]
```
| LL | Description                                                               |
|----|---------------------------------------------------------------------------|
| 00 | Null mask is contained in the last 5 bits of the first byte                |
| 01 | Null mask is contained in the last 5 bits of the first byte + next byte    |
| 10 | Null mask is contained in the last 5 bits of the first byte + next 2 bytes |
| 11 | Null mask is contained in the last 5 bits of the first byte + next 3 bytes |

This results in a maximum of 29 optional fields and a minimum of 5.
#### Long null mask
```
1L000000 [null mask length bytes] [null mask data bytes]
```
| L | Description                                                                                         |
|---|-----------------------------------------------------------------------------------------------------|
| 0 | Length of the null mask (in bytes) is contained in the last 6 bits of the first byte                |
| 1 | Length of the null mask (in bytes) is contained in the last 6 bits of the first byte + next 2 bytes |

This results in a maximum of 33554432 optional fields and a minimum of 512.
### Array
There are two types of array: short array and long array; the array is also used for strings (in which case it's just an array of characters).

#### Short array
```
00000000 [array items]
```
First bit is 0 and the last 7 bits contain the length of the array, resulting in a maxmimum of 128 array items.
#### Long array
```
1L000000 [array length bytes] [array items]
```
| L | Description                                                         |
|---|---------------------------------------------------------------------|
| 0 | Length of array in the last 6 bits of the first byte + next byte    |
| 1 | Length of array in the last 6 bits of the first byte + next 2 bytes |

# A3D1
Oldest version of the format which uses the alternativa protocol serialisation format.
## Research materials
- [Alternativa3D engine parser](https://github.com/AlternativaPlatform/Alternativa3D/blob/master/src/alternativa/engine3d/loaders/ParserA3D.as)
## Format
```c
struct A3D1
{

};
```

# A3D2
Newest version supported by the opensource flash Alternativa3D engine, also uses the alternativa protocol serialisation format (like A3D1).
## Research materials
- [Alternativa3D engine parser](https://github.com/AlternativaPlatform/Alternativa3D/blob/master/src/alternativa/engine3d/loaders/ParserA3D.as)
- [Official design document]()
## Format
```c
struct A3D2
{

};
```

# A3D3
Proprietary format only used in the Kotlin rewrite of the Alternativa3D engine, completely different from previous versions.
## Research materials
- [Tanki Online](https://tankionline.com/play/)
- [Research efforts on github](https://github.com/davidejones/alternativa3d_tools/issues/9)
## Format
```c
struct A3D3
{

};
```