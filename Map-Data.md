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

# Creation
To create a Map you need an image with the following colours:
<table>
  <tr>
    <th>Function</th>
    <th>Colour</th>
    <th>RGB</th>
  </tr>
  <tr style="background-color:grey;">
    <td>Path</td>
    <td><b>Black</b></td>
    <td>(0,0,0)</td>
  </tr>
  <tr style="background-color: #6060ff;">
    <td>Water</td>
    <td><b>Blue</b></td>
    <td>(0,0,1)</td>
  </tr>
  <tr style="background-color:lime;">
    <td>Grass</td>
    <td><b>Green</b></td>
    <td>(0,1,0)</td>
  </tr>
  <tr style="background-color:cyan;">
    <td>Bridge</td>
    <td><b>Cyan</b></td>
    <td>(0,1,1)</td>
  </tr>
  <tr style="background-color:red;">
    <td>-</td>
    <td><b>Red</b></td>
    <td>(1,0,0)</td>
  </tr>
  <tr style="background-color:magenta;">
    <td>-</td>
    <td><b>Magenta</b></td>
    <td>(1,0,1)</td>
  </tr>
  <tr style="background-color:yellow;">
    <td>Cat (Player 2)</td>
    <td><b>Yellow</b></td>
    <td>(1,1,0)</td>
  </tr>
  <tr style="background-color:white;">
    <td>Cat (Player 1)</td>
    <td><b>White</b></td>
    <td>(1,1,1)</td>
  </tr>
</table>

Each pixel in an image represents one node. The typical size is 34x18 pixels.
A PNG image with the previous dimensions need to be created and provided to the creator script:
`perl chonkermap.pl myimage.png mymap.chonkmap`