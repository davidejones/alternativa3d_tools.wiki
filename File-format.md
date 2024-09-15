There are currently 3 major version of the A3D format: A3D1, A3D2 and A3D3 which are supported by different version of the Alternativa3D engine. A3D1 and A3D2 are supported by the latest flash release of the Alternativa3D engine (8.32.0), whilst A3D3 is only supported by the proprietary Kotlin rewrite of Alternativa3D that is currently only used in the game Tanki Online (this version of the engine only support A3D3 and not A3D1 or A3D2).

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