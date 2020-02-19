[Code reference is here](https://github.com/electroball09/GRPExplorer/blob/master/GRPExplorerLib/YetiObjects/YetiDataTable.cs#L11)

### Specification

Data Table header:
| Name | Type | Description | 
| --- | --- | --- |
| NumColumns | `int` | Number of columns in the data table | 
| NumRows | `int` | Number of rows in the data table |
| Columns | `ColumnDescriptor[]` | An array of the column descriptors in the data table |

ColumnDescriptor:
| Name | Type | Description | 
| --- | --- | --- |
| Name | `string` | Name of the column |
| Type | `ColumnType` | Type of the data in the column |
| Default | `(any)` | The default value for any row in this column |

ColumnType:
| Key | Name | Description |
| --- | --- | --- |
| `0x01` | Int | integer | 
| `0x02` | Float | float |
| `0x03` | String | string (null-terminated) |
| `0x04` | AssetKey | reference to an asset file's unique key |

### Information
Datatables are broken down into columns and rows.  Each column contains one or more rows containing data of a specific type.  Each column can have only data of one type.

The datatable format begins with two integers; one for the number of columns and one for the number of rows.  After that, there is an array of column descriptors.  Each descriptor contains the name of the column, the type of the data in the column, and a default value.

After the column descriptors, the data in the table is stored.  It is essentially just a list of rows.  Each row contains an entry for each column.