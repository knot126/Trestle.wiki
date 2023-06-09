Postcode files are a container (archive) format for game assets, similar in design to ZIP but made for Trestle.

They are named after the very unwise mistranslation of "ZIP file" to "postcode file" in UK English versions of Windows 11 during mid-2023.

## Format

Please note that the file goes *backwards*: you end with the main header and the files are stored at the start.

Also, please note that there is no extra padding (e.g. storage is packed), and everything should be little endian.

### Main header

Starting at `EOF - sizeof(MainHeader)`:

| Type/Size | Name | Description |
| -- | -- | -- |
| `uint32_t` | `file_count` | The number of files in the archive |
| `uint32_t` | `entry_start` | Offset from the start of the hive to the file entry list |
| `uint32_t` | `extra` | Offset from the start of the file to the extra data chunk |
| `uint32_t` | `identifier` | Always the value `"HIVE"` |

The entry for each file:

| Type/Size | Name | Description |
| -- | -- | -- |
| `string` | `file_name` | The name of the file as an inline `NUL` terminated string |
| `uint32_t` | `file_length` | The length of the file |
| `uint32_t` | `entry_start` | Offset from the start of the hive to the file data |
| `uint8_t:2` | `method` | Method of compression (upper 2 bits) |
| `uint8_t:2` | `encryption` | Method of compression (mid 2 bits) |
| `uint8_t:4` | `flags` | Flags assocaited with the file (lower 4 bits) |

### Flags

```c
enum {
    PCZ_FLAG_SIGNED = (1 << 0),
    PCZ_FLAG_COMMENT = (1 << 1),
    PCZ_FLAG_RESERVED3 = (1 << 2),
    PCZ_FLAG_RESERVED4 = (1 << 3),
};
```

### Methods

```c
enum {
    PCZ_METHOD_UNCOMPRESSED = 0,
    PCZ_METHOD_LMZA = 1,
    PCZ_METHOD_USHORT_RLE = 2,
};
```

### Encryption

```c
enum {
    PCZ_ENCRYPT_NONE = 0,
    PCZ_ENCRYPT_SEA2 = 1,
    PCZ_ENCRYPT_CHACHA20 = 2,
    PCZ_ENCRYPT_AES256_CTR = 3,
};
```