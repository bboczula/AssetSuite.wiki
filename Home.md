Welcome to the AssetSuite wiki!

# Interface
Asset suite is a library that will allow you to load images and meshes, from the disc to local memory. The procedure is divided into three phases: loading from file, decoding and getting the result to the user. Both meshes and images have their own functions. The main functions are:
* `MeshLoad` and `ImageLoad` - for loading assets from files
* `MeshDecode` and `ImageDecode` - for decoding raw files or compressed images
* `MeshGet` and `MeshDecode` - for returning the result, could have additional flags
