Every file in contained in a bigfile is separated into a header and a payload.  Every file is prefixed with information about the size of the file.

### Size prefix
Depending on whether or not this file was compressed, the size can be one of two things:

Uncompressed:  
| Size | Description |
| --- | --- |
| 4 | Simply the size of the file without padding |

Compressed:  
| Size | Description |
| --- | --- |
| 4 | The size of the compressed file data |
| 4 | The size of the file after decompression |

In the compressed version the first field includes the 4 bytes for the decompressed size.  I would assume this is because the compressed data is read from disk and then is decompressed verbatim in memory.  In my program the decompression happens as the data is being read from the disk.

### Header
Every file has a length-prefixed list of references to other file keys, to be used in loading and unloading the file.  Every file this list references must be loaded in addition to this file. (See: [[Loading Files|Loading Files]])

The header may contain invalid references (e.g. reference to key `0xFFFFFFFF`), these can be skipped.  The header can also have a length of `0`; this just means the file doesn't need any other files to function (however, other files may need this file to function).

File references are also used in the function of the file itself.  For example, a [[material | Material File]] will reference a number of textures as well as a shader.  These are then used to construct the material which will be applied to a model to give it shading.


### Payload
The payload contains the actual file data.  This varies wildly depending on the type of the file.  See [[file types | File Types]].