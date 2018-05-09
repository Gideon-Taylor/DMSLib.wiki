## Overview 
The DefaultDDLs Section is a series of binary structures

| Size | Description |
| ---- | ----------- |
| 0x04 | DDL Model Count |
| ??   | [DDLModel](#DDLModel) structure (repeated for count) |
| 0x04 | Unknown Value|
| 0x04 | DDL Parameter Count|
| ??   | [DDLParameter](#DDLParameter) structure (repeated for count) |
| 0x04 | Tablespace DDL Parameter Override Count|
| ??   | [TablespaceParamOverride](#TablespaceParamOverride) structure (repeated for count)|

**note**: All DDLModel structures are written first, then all parameters are written, in the order that the DDLModel structures were.

## DDLModel

| Size | Description |
| ---- | ----------- |
| 0x04 | Unknown Value |
| 0x04 | Unknown Value |
| 0x04 | Parameter Count |
| 0x02 | [Statement Type](#Statement-Types) |
| 0x02 | [Platform ID](#Platform-IDs) |
| 0x04 | DDL Statement Length |
| ??   | Unicode DDL Statement |

## DDLParameter

| Size | Description |
| ---- | ----------- |
| 0x04 | Unknown Value |
| 0x02 | [Statement Type](#Statement-Types) |
| 0x02 | [Platform ID](#Platform-IDs) |
| 0x04 | Parameter Name Length |
| ??   | Unicode Parameter Name |
| 0x04 | Parameter Value Length |
| ??   | Unicode Parameter Value |
| 0x04 | Unknown Value |

## TablespaceParamOverride

| Size | Description |
| ---- | ----------- |
| 0x04 | Sizing Set |
| 0x02 | [Platform ID](#Platform-IDs) |
| 0x04 | Parameter Name Length |
| ??   | Unicode Parameter Name |
| 0x04 | Parameter Value Length |
| ??   | Unicode Parameter Value |
| 0x04 | DB Name Length |
| ??   | Unicode DB Name |
| 0x04 | Tablespace Name Length |
| ??   | Unicode Tablespace Name |
| 0x04 | Unknown Value |

## Statement Types
The statement type field can have one of the following values

| Value | Description |
| ---- | ----------- |
| 1 | Table |
| 2 | Index |
| 3 | Tablespace |
| 4 | Update Statistics Low |
| 5 | Update Statistics High |

## Platform IDs
The platform ID field can have one of the following values

| Value | Description |
| ---- | ----------- |
| 0 | SQLBase |
| 1 | DB2 |
| 2 | Oracle |
| 3 | Informix |
| 4 | DB2/Unix |
| 5 | ALLBASE |
| 6 | Sybase |
| 7 | Microsoft |
| 8 | DB2/400 |