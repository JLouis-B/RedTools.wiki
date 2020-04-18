

To build the project yourself, the following libraries are needed :
- [Qt 5](https://www.qt.io/)
- [Irrlicht trunk](https://sourceforge.net/projects/irrlicht/) (Irrlicht 1.8.4 and lower aren't supported) that you compile yourself.<br/>
I also recommend to manually apply these changes to Irrlicht :
1. Enable the DDS loader in IrrCompileConfig.h
2. Apply [this fix](http://irrlicht.sourceforge.net/forum/viewtopic.php?t=43004) to the DDS loader 
3. Replace the B3D mesh exporter by [this one](http://irrlicht.sourceforge.net/forum/viewtopic.php?f=2&t=50067&start=15) (should be integrated into Irrlicht soon)
- [Assimp](https://github.com/assimp/assimp) with IrrAssimp (IrrAssimp is directly integrated into the project)
Assimp can be disabled by :
1. Disabling COMPILE_WITH_ASSIMP in CompileConfig.h
2. Removing the IrrAssimp files in the W2ENT_QT.pro file
- [LZ4 library](https://github.com/lz4/lz4)
- [Snappy library](http://google.github.io/snappy/)

The paths to theses libraries are configured in the W2ENT_QT.pro file of the project