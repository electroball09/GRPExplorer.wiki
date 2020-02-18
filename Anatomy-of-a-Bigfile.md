## Anatomy

The Bigfile is separated into five sections.
 1. Segment header
 2. Bigfile header
 3. File allocation table
 4. Folder table
 5. Data segment

(Note: sizes are not to scale.)
![](https://i.imgur.com/wR3LczM.png)


### Segment header
[Structure is here](https://github.com/electroball09/GRPExplorer/blob/master/GRPExplorerLib/BigFile/BigFileMetadata.cs#L12)

At some point in Yeti's lifetime Ubisoft added the ability to split the bigfile into multiple physical files called segments.  The segment header contains information on the segment index as well as other information.  It also contains the bigfile signature.  Lastly, it contains the offset at which the bigfile segment starts.


### Bigfile header
[Structure is here](https://github.com/electroball09/GRPExplorer/blob/master/GRPExplorerLib/BigFile/BigFileMetadata.cs#L12)

The bigfile header contains information about the bigfile itself, including the version, and more importantly, the number of files and folders contained within.


### File allocation table
[Structure is here](https://github.com/electroball09/GRPExplorer/blob/master/GRPExplorerLib/BigFile/Versions/BigFileVersion_GRP.cs#L47)

The structure of an entry in this table is as follows:
| Name | Bytes | Description |
| --- | --- | --- |
| Offset | 4 | 8-byte aligned offset into the data segment |
| Key | 4 | Unique identifier per file used by file structure and code to reference this file |
| Unk_01 | 4 | Unknown (further research needed) |
| File Type | 2 | File type identifier (see [[File Types | File Types]] |
| Folder | 2 | Folder identifier this file is contained in |
| Time Stamp | 4 | Presumably the time stamp this file was packaged into the bigfile | 
| Flags (?) | 4 | File flags (further research needed) |
| File number (?) | 4 | Presumably the order this file was processed |
| CRC32 | 4 | File checksum | 
| Name | 60 | File name | 
| Unk_03 | 4 | Unknown (further research needed) |
| ZIP | 4 | Boolean determining whether or not this file was compressed with zlib |


### Folder table
[Structure is here](https://github.com/electroball09/GRPExplorer/blob/master/GRPExplorerLib/BigFile/Versions/BigFileVersion_GRP.cs#L108)

The structure of an entry in this table is as follows
| Name | Bytes | Description |
| --- | --- | --- |
| Unk_01 | 2 | Unknown (related to folder hierarchy, further research needed) |
| Unk_02 | 2 | Unknown (related to folder hierarchy, further research needed) |
| Previous folder | 2 | Index of the parent folder of this folder | 
| Next folder | 2 | Index of the first child folder of this folder |
| Unk_03 | 2 | Unknown (related to folder hierarchy, further research needed) |
| Name | 54 | Folder name |


### Data segment
The data segment is where all file data for the game is stored.  Every file is padded to 8-byte alignment.