**Trestle Packs** (`.tpk`), **Bundle** (`.bundle`) or **Hive** (`.hive`) files are a container (archive) format for game assets, similar in design to ZIP but made for Trestle.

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
| `uint32_t` | `identifier` | Always the value `'Trpk'` (may be `'Hive'` for hive files) |

### File entries

The entry for each file:

| Type/Size | Name | Description |
| -- | -- | -- |
| `string` | `file_name` | The name of the file as an inline `NUL` terminated string |
| `uint32_t` | `file_length` | The length of the file |
| `uint32_t` | `entry_start` | Offset from the start of the hive to the file data |
| `uint8_t:2` | `method` | Method of compression (upper 2 bits) |
| `uint8_t:2` | `encryption` | [DEPRECATED] Method of encryption (mid 2 bits) |
| `uint8_t:4` | `flags` | Flags assocaited with the file (lower 4 bits) |
| `byte_t[]` | `hash` | Hash of the file (length given in extra options, zero if no extra options) |

#### Flags

```c
enum {
    TR_BUNDLE_FLAG_RESERVED1 = (1 << 0),
    TR_BUNDLE_FLAG_RESERVED2 = (1 << 1),
    TR_BUNDLE_FLAG_RESERVED3 = (1 << 2),
    TR_BUNDLE_FLAG_RESERVED4 = (1 << 3),
};
```

#### Compression

```c
enum {
    TR_BUNDLE_COMPRESSION_UNCOMPRESSED = 0,
};
```

#### Encryption

> **Note**: We have decided not to support encryption for individual files. All encryption is now done using section encryption.

```c
enum {
    TR_BUNDLE_ENCRYPT_NONE = 0,
    TR_BUNDLE_ENCRYPT_SEA2 = 1,
    TR_BUNDLE_ENCRYPT_CHACHA20 = 2,
};
```

### Extra data header

| Type/Size | Name | Description |
| -- | -- | -- |
| `uint32_t` | `count` | Number of extra data entries |

### Extra data entry

| Type/Size | Name | Description |
| -- | -- | -- |
| `uint32_t` | `type` | Type of extra data |
| `uint32_t` | `size` | Size of the extra data (does not include this header) |

#### Types

```c
enum {
    TR_BUNDLE_EXTRA_TYPE_INVALID = 0,
    TR_BUNDLE_EXTRA_TYPE_SECTION_ENCRYPTION_INFO = 1,
    TR_BUNDLE_EXTRA_TYPE_SECTION_ENCRYPTION_KEY = 2,
    TR_BUNDLE_EXTRA_TYPE_DIGITAL_SIGNATURE = 3,
    TR_BUNDLE_EXTRA_TYPE_HASH_FUNCTION_INFO = 4,
    TR_BUNDLE_EXTRA_TYPE_METADATA = 5,
};
```

### Extra Data: Section encryption info

This contains info on a part of the file that is encrypted. This is very similar to Apple's MachO encryption info load command for FairPlay DRM.

Hopefully obviously, the header and extra data cannot be encrypted as they are used to provide information about the encrypted parts.

| Type/Size | Name | Description |
| -- | -- | -- |
| `uint32_t` | `id` | The ID of the section encryption |
| `uint32_t` | `type` | Type of encryption used |
| `uint32_t` | `offset` | Start of encrypted data |
| `uint32_t` | `length` | The amount of data that is encrypted |
| `byte_t[]` | `nonce` | The nonce used for this encryption |

#### Types

| Type | ID | Nonce size | Security level |
| -- | -- | -- | -- |
| `TR_BUNDLE_ENCRYPTION_TYPE_SEA2` | `1` | N/A | N/A |
| `TR_BUNDLE_ENCRYPTION_TYPE_CHACHA20` | `2` | 64-bits | 256-bits |

### Extra Data: Section encryption key

This is used to proivde the encryption key. This can be useful to obfuscate the contents of the bundle while still letting it be playable. If this is not provided and the bundle is encrypted, it will attempt to load from the local mechine and if that doesn't work, the user will be prompted for a password to use the bundle.

The intended use case is for you to lock bundles to local mechines in order to prevent leaks. If you are very serious about locking down bundles, you should also probably include a file in the signed file info section that is unique to each bundle so that you can track any leaks that do happen.

| Type/Size | Name | Description |
| -- | -- | -- |
| `uint32_t` | `id` | ID of the section we have the key for |
| `byte_t[]` | `key` | Encryption key data |

### Extra Data: Digital signature

Contains the digital signature. Note that the digital signature signs the file info structure (i.e. the part with the file hashes) and **does not sign the entire bundle**.

| Type/Size | Name | Description |
| -- | -- | -- |
| `uint32_t` | `type` | The type of digital signature to use |
| `byte_t[]` | `signature` | Digital signature data, length depending on algorithm |

#### Types

| Type | ID | Size | Security level |
| -- | -- | -- | -- |
| `TR_BUNDLE_DIGITAL_SIGNATURE_TYPE_UKNOWN` | `1` | ?? | ?? |

### Extra Data: Hash function info

Contains info about the hash function to use for file hashes.

| Type/Size | Name | Description |
| -- | -- | -- |
| `uint32_t` | `type` | The type of hash function to use |

#### Type

| Type | ID | Size | Security level | Allowed with Digital Signature Info |
| -- | -- | -- | -- | -- |
| `TR_BUNDLE_HASH_FUNCTION_CHECKSUM_DJB2` | `1` | 4 B | 16-bits | No |
| `TR_BUNDLE_HASH_FUNCTION_SHA3_256` | `3` | 32 B | 128-bits | Yes |
| `TR_BUNDLE_HASH_FUNCTION_SHA3_384` | `4` | 48 B | 192-bits | Yes |
| `TR_BUNDLE_HASH_FUNCTION_SHA3_512` | `5` | 64 B | 256-bits | Yes |

### Extra Data: Metadata

| Type/Size | Name | Description |
| -- | -- | -- |
| `uint64_t` | `created` | Time this archive was created |
| `uint32_t` | `version` | The Trestle version |
| `string` | `utility` | The tool used to create the bundle |