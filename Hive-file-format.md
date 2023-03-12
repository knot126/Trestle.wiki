Hive files are a container (archive) format for game assets, similar in design to ZIP but made for Trestle.

## Format

Please note that the file goes *backwards*: you end with the main header and the files are stored at the start.

Also, please note that there is no extra padding (e.g. storage is packed), and everything should be little endian.

### Main header

Starting at `EOF - sizeof(MainHeader)`:

| Type/Size | Name | Description |
| -- | -- | -- |
| `uint32_t` | `file_count` | The number of files in the archive |
| `uint32_t` | `entry_start` | Offset from the start of the hive to the file entry list |
| `uint32_t` | `extra` | Extra data, not used right now |
| `uint32_t` | `identifier` | Always the value `"HIVE"` |

The entry for each file:

| Type/Size | Name | Description |
| -- | -- | -- |
| `string` | `file_name` | The name of the file as an inline `NUL` terminated string |
| `uint32_t` | `file_length` | The number of files in the archive |
| `uint32_t` | `entry_start` | Offset from the start of the hive to the file data |
| `uint16_t` | `flags` | Flags assocaited with the file |

Then everything is followed by the file data.

### Flags

```c
enum {
    HV_ALWAYS_ENABLED = (1 << 0),
    HV_ENCRYPTED_SEA2 = (1 << 1),
    HV_ENCRYPTED_CHACHA20 = (1 << 2),
    HV_COMPRESSED = (1 << 3),
    
};
```