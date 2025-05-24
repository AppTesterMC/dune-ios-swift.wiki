Creative Voice is an audio sound format created by Creative Labs.

Files usually have .VOC extension and are still supported by a few players like [VLC](https://www.videolan.org/vlc/) or [Audacity](https://www.audacityteam.org/).

# Format versions

| Platform | VOC revision |
| --- | --- |
| Floppy | v1.10 (0x010A) |
| PC-CD | v1.20 (0x0114) |

# Header

| Type | Size | Name | Comments |
| --- | --- | --- | --- | 
| String | 20 bytes | Signature | Should be "Creative Voice File\x1A" |
| UINT16LE | 2 bytes | Header size | Should be 26, includes the 20 bytes of the format name |
| UINT16 | 2 bytes | Version | Higher-order byte is major version, Lowest-order byte is the minor revision. |
| UINT16LE | 2 bytes | Checksum | See below |

Checksum is calculated using the version. The formula to verify it is:
```
CHECKSUM = (~VERSION + 0X1234) & 0xFFFF
```

# Data blocks




