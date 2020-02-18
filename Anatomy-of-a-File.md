Every file in contained in a bigfile is separated into a header and a payload.  Every file is prefixed with information about the size of the file.

### Size prefix
Depending on whether or not this file was compressed, the size can be one of two things:

1. If not compressed, the prefix is simply a 4 byte integer of the length of the file (not including any 8-byte padding).
2. If compressed, the prefix is a 4-byte integer of the physical size of the file compressed, and then a 4-byte integer of the size the file should be after decompression.

### Header
Every file has a length-prefixed list of references to other file keys, to be used in loading and unloading the file.  Every file this list references must be loaded in addition to this file.

The header may contain invalid references (e.g. reference to key `0xFFFFFFFF`), these can be skipped.  The header can also have a length of `0`; this just means the file doesn't need any other files to function (however, other files may need this file to function).

File references are also used in the function of the file itself.  For example, a [[material | Material File]] will reference a number of textures as well as a shader.  These are then used to construct the material which will be applied to a model to give it shading.


### Payload
The payload contains the actual file data.  This varies wildly depending on the type of the file.  See [[file types | File Types]].