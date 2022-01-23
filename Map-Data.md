# Meta
A map for this game is stored with `.chonkmap` mimetype.
**Binary order**
- **Title** 64 Bytes
- **Style** 32 Bytes
- **Width** 1 Byte
- **Width** 1 Byte
- **Cat-Count** 1Byte
- **Reserved** 16Byte
# Mapdata
1 nibble per node

The Map-Data length gets calculated based on the above Metadata, hence the length cannot be constantly defined.