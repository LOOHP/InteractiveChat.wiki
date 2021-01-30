## Definitions
InteractiveChat communicates by sending packets through plugin messaging to transfer data between backend servers and the proxy. A packet is a sequence of bytes sent over using plugin messaging. The meaning of a packet depends on its packet ID.

### Data Types
|Data Type|Size (Byte)|Encode|Notes|
|---|---|---|---|
|Boolean|1|Either false or true|True is encoded as 0x01, false as 0x00.|
|Byte|1|An integer between -128 and 127|Signed 8-bit integer, two's complement.|
|Short|2|An integer between -32768 and 32767|Signed 16-bit integer, two's complement.|
|Int|4|An integer between -2147483648 and 2147483647|Signed 32-bit integer, two's complement.|
|Long|8|An integer between -9223372036854775808 and 9223372036854775807|Signed 64-bit integer, two's complement.|
|String|≥ 4|A sequence of Unicode scalar values|Usually a UTF-8 string prefixed with its size in bytes as an Int.|
|ItemStack|≥ 4|See below||
|Inventory|≥ 4|See below||
|UUID|16|A [UUID](http://en.wikipedia.org/wiki/Universally_unique_identifier)|Encoded as an unsigned 128-bit integer (or two unsigned 64-bit integers: the most significant 64 bits and then the least significant 64 bits)|
|Optional X|0 or size of X|A field of type X, or nothing|Whether or not the field is present must be known from the context.|
|Array of X|Count times size of X|Zero or more fields of type X|The count must be known from the context.|

\
**ItemStack**
<table>
<thead>
  <tr>
    <th colspan="3">Field Name</th>
    <th>Field Type</th>
    <th>Notes</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td colspan="3">Encoding Format</td>
    <td>Byte</td>
    <td>Determine which ItemStack encoding scheme is used below</td>
  </tr>
  <tr>
    <td rowspan="8">ItemStack</td>
    <td><center><b>Encoding Format</b></center></td>
    <td><center><b>Field Name</b></center></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>0</td>
    <td>ItemStack</td>
    <td>String</td>
    <td>ItemStack encoding as a String with the key "i" serialized into YAML using Bukkit API</td>
  </tr>
  <tr>
    <td rowspan="6">1</td>
    <td>Is Present</td>
    <td>Boolean</td>
    <td>If the ItemStack is not null</td>
  </tr>
  <tr>
    <td>Material</td>
    <td>Optional String</td>
    <td>The ItemStack's material encoded as a String using <a href="https://github.com/CryptoMorin/XSeries" target="_blank" rel="noopener noreferrer">XMaterial</a>, only if Is Present is true</td>
  </tr>
  <tr>
    <td>Amount</td>
    <td>Optional Int</td>
    <td>The size of the ItemStack, only if Is Present is true</td>
  </tr>
  <tr>
    <td>Is Damagable</td>
    <td>Optional Boolean</td>
    <td>If the ItemStack is damable, only if Is Present is true</td>
  </tr>
  <tr>
    <td>Durability</td>
    <td>Optional Int</td>
    <td>The ItemStack's durability, only if Is Present is true and Is Damagable is true</td>
  </tr>
  <tr>
    <td>NBT</td>
    <td>Optional String</td>
    <td>The ItemStack's NBT tag encoded as Mojangson, only if Is Present is true</td>
  </tr>
</tbody>
</table>