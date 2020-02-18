In every bigfile, there is a File Allocation Table (FAT) ([[see here|Anatomy of a Bigfile]]).

The FAT contains a list of all files in the data segment, including information about their name, size, and globally-unique key.

Each entry is structured as follows:
[Structure is here](https://github.com/electroball09/GRPExplorer/blob/master/GRPExplorerLib/BigFile/Versions/BigFileVersion_GRP.cs#L47)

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