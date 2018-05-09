## Overview 
The DefaultDDLs Section is a big binary section that is encoded using the [encoding scheme](EncodingScheme). 

The encoded information is wrapped by lines with just a `/` on them, for example:
<pre>
/
B(BCAAAAAAAAAAAAAAAAAAAAAAABAAAAAAABAAABAAKEAAAAAA)A(C)B(AA)A(R)B(AA)A(E)
A()B(AA)A(A)B(AA)A(T)B(AA)A(E)B(AA)A( )B(AA)A(T)B(AA)A(A)B(AA)A(B)B(AA)
B()A(L)B(AA)A(E)B(AA)A( )B(AA)A(*)B(AA)A(*)B(AA)A(O)B(AA)A(W)B(AA)A(N)
A()B(AA)A(E)B(AA)A(R)B(AA)A(*)B(AA)A(*)B(AA)A(.)B(AAFLAA)A(T)B(AA)A(B)
A()B(AA)A(N)B(AA)A(A)B(AA)A(M)B(AA)A(E)B(AAFNAA)A( )B(AA)A(\()B(AAFLAA)
...
/
</pre>

Once decoded the bytes represent a series of structures.

| Size | Description |
| ---- | ----------- |
| 0x04 | DDL Model Count |
| ??   | [DDLModel](#ddlmodel) structure (repeated for count) |
| 0x04 | Unknown Value|
| 0x04 | DDL Parameter Count|
| ??   | [DDLParameter](#ddlparameter) structure (repeated for count) |
| 0x04 | Tablespace DDL Parameter Override Count|
| ??   | [TablespaceParamOverride](#tablespaceparamoverride) structure (repeated for count)|

**note**: All DDLModel structures are written first, then all parameters are written, in the order that the DDLModel structures were.

## DDLModel

| Size | Description |
| ---- | ----------- |
| 0x04 | Unknown Value |
| 0x04 | Unknown Value |
| 0x04 | Parameter Count |
| 0x02 | [Statement Type](#statement-types) |
| 0x02 | [Platform ID](#platform-ids) |
| 0x04 | DDL Statement Length |
| ??   | Unicode DDL Statement |

## DDLParameter

| Size | Description |
| ---- | ----------- |
| 0x04 | Unknown Value |
| 0x02 | [Statement Type](#statement-types) |
| 0x02 | [Platform ID](#platform-ids) |
| 0x04 | Parameter Name Length |
| ??   | Unicode Parameter Name |
| 0x04 | Parameter Value Length |
| ??   | Unicode Parameter Value |
| 0x04 | Unknown Value |

## TablespaceParamOverride

| Size | Description |
| ---- | ----------- |
| 0x04 | Sizing Set |
| 0x02 | [Platform ID](#platform-ids) |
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