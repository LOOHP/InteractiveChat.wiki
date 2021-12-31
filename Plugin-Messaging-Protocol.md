# WORK IN PROGRESS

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
|Byte Array|Varies|Depends on context|This is just a sequence of zero or more bytes, its meaning should be explained somewhere else, e.g. in the packet description.|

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

\
**Inventory**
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
    <td>Determine which Inventory encoding scheme is used below</td>
  </tr>
  <tr>
    <td colspan="3">Has Title</td>
    <td>Boolean</td>
    <td>Whether the Inventory has a title</td>
  </tr>
  <tr>
    <td colspan="3">Title</td>
    <td>Optional String</td>
    <td>Only if Has Title is true</td>
  </tr>
  <tr>
    <td rowspan="4">Inventory</td>
    <td><center><b>Encoding Format</b></center></td>
    <td><center><b>Field Name</b></center></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>0</td>
    <td>Inventory</td>
    <td>String</td>
    <td>Inventory encoded as a base64 String, see below</td>
  </tr>
  <tr>
    <td rowspan="2">1</td>
    <td>Size</td>
    <td>Int</td>
    <td>The size of the Inventory</td>
  </tr>
  <tr>
    <td>Contents</td>
    <td>Array of ItemStack</td>
    <td>One ItemStack for each slot in Size</td>
  </tr>
</tbody>
</table>

\
**Example on encoding and decoding a Inventory Base64 Hash**
```java
public static String toBase64(Inventory inventory) throws IllegalStateException {
    try {
	ByteArrayOutputStream outputStream = new ByteArrayOutputStream();
	BukkitObjectOutputStream dataOutput = new BukkitObjectOutputStream(outputStream);
	     
	// Write the size of the inventory
	dataOutput.writeInt(inventory.getSize());
	    
	// Save every element in the list
	for (int i = 0; i < inventory.getSize(); i++) {
	    dataOutput.writeObject(inventory.getItem(i));
	}
	        
	// Serialize that array
        dataOutput.close();
        return Base64Coder.encodeLines(outputStream.toByteArray());
    } catch (Exception e) {
        throw new IllegalStateException("Unable to save item stacks.", e);
    }
}
	    
public static Inventory fromBase64(String data, String title) throws IOException {
    try {
	ByteArrayInputStream inputStream = new ByteArrayInputStream(Base64Coder.decodeLines(data)); 
        BukkitObjectInputStream dataInput = new BukkitObjectInputStream(inputStream);
	Inventory inventory = null;
	if (title == null || title.equals("")) {
	    inventory = Bukkit.getServer().createInventory(null, dataInput.readInt());
	} else {
	    inventory = Bukkit.getServer().createInventory(null, dataInput.readInt(), title);
	}
	// Read the serialized inventory
	for (int i = 0; i < inventory.getSize(); i++) {
	    inventory.setItem(i, (ItemStack) dataInput.readObject());
	}
	    
	dataInput.close();
	return inventory;
    } catch (ClassNotFoundException e) {
        throw new IOException("Unable to decode class type.", e);
    }
}
```

***

### Packet
Due to plugin messaging packets having a limit of 32767 bytes, packets are compressed and then split into chunks.

\
**Format**
|Field Name|Field Type|Notes|
|---|---|---|
|Packet Number|Int|A randomly generated Integer for each packet (Same for each chunk of the same packet)|
|Packet ID|Byte||
|Is Last Chunk|Boolean|Whether this chunk is the last chunk sent for this packet|
|Data|Byte Array|Depends on the packet ID, see the sections below|

**Compression**
```java
public static byte[] compress(byte[] data) throws IOException {
    Deflater deflater = new Deflater();
    deflater.setInput(data);
    deflater.setLevel(Deflater.BEST_SPEED);
    ByteArrayOutputStream outputStream = new ByteArrayOutputStream(data.length);
    deflater.finish();
    byte[] buffer = new byte[1024];
    while (!deflater.finished()) {
    	int count = deflater.deflate(buffer); // returns the generated code... index
    	outputStream.write(buffer, 0, count);
    }
    outputStream.close();
    byte[] output = outputStream.toByteArray();
    return output;
}

public static byte[] decompress(byte[] data) throws IOException, DataFormatException {
    Inflater inflater = new Inflater();
    inflater.setInput(data);
    ByteArrayOutputStream outputStream = new ByteArrayOutputStream(data.length);
    byte[] buffer = new byte[1024];
    while (!inflater.finished()) {
    	int count = inflater.inflate(buffer);
    	outputStream.write(buffer, 0, count);
    }
    outputStream.close();
    byte[] output = outputStream.toByteArray();
    return output;
}
```

***
### Proxy to Backend
**Player List Data**
<table>
<thead>
  <tr>
    <th>Packet ID</th>
    <th>Bound To</th>
    <th colspan="2">Field Name</th>
    <th>Field Type</th>
    <th>Notes</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="4">0x00</td>
    <td rowspan="4">Backend</td>
    <td colspan="2">Size</td>
    <td>Int</td>
    <td>The amount of players in the following array</td>
  </tr>
  <tr>
    <td rowspan="3">Array</td>
    <td>Server</td>
    <td>String</td>
    <td>The name of the server in which the player is connected</td>
  </tr>
  <tr>
    <td>UUID</td>
    <td>UUID</td>
    <td>The player's UUID</td>
  </tr>
  <tr>
    <td>Display Name</td>
    <td>String</td>
    <td>The player's display name</td>
  </tr>
</tbody>
</table>

**Ping and Encoding Formats**
<table>
<thead>
  <tr>
    <th>Packet ID</th>
    <th>Bound To</th>
    <th>Field Name</th>
    <th>Field Type</th>
    <th>Notes</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="3">0x01</td>
    <td rowspan="3">Backend</td>
    <td>Delay</td>
    <td>Int</td>
    <td>The expected latency of the network</td>
  </tr>
  <tr>
    <td>ItemStack Encoding Format</td>
    <td>Short</td>
    <td>The format which should be used in upcoming packets</td>
  </tr>
  <tr>
    <td>Inventory Encoding Format</td>
    <td>Short</td>
    <td>The format which should be used in upcoming packets</td>
  </tr>
</tbody>
</table>

### Backend to Backend through Proxy
**Forward Mention Player Pair**
<table>
<thead>
  <tr>
    <th>Packet ID</th>
    <th>Bound To</th>
    <th>Field Name</th>
    <th>Field Type</th>
    <th>Notes</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2">0x02</td>
    <td rowspan="2">Backend through Proxy</td>
    <td>Sender</td>
    <td>UUID</td>
    <td></td>
  </tr>
  <tr>
    <td>Receiver</td>
    <td>UUID</td>
    <td></td>
  </tr>
</tbody>
</table>

**Forward Player Equipment**
<table>
<thead>
  <tr>
    <th>Packet ID</th>
    <th>Bound To</th>
    <th>Field Name</th>
    <th>Field Type</th>
    <th>Notes</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="3">0x03</td>
    <td rowspan="3">Backend through Proxy</td>
    <td>Player</td>
    <td>UUID</td>
    <td></td>
  </tr>
  <tr>
    <td>Size</td>
    <td>Byte</td>
    <td>The size of the following array</td>
  </tr>
  <tr>
    <td>Array of ItemStack</td>
    <td>ItemStack</td>
    <td>The player's equipment. 0: Helmet, 1: Chestplate, 2: Leggings, 3: Boots, 4: Mainhand, 5: Offhand (If offhand is present)</td>
  </tr>
</tbody>
</table>

**Forward Player Inventory**
<table>
<thead>
  <tr>
    <th>Packet ID</th>
    <th>Bound To</th>
    <th>Field Name</th>
    <th>Field Type</th>
    <th>Notes</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="3">0x04</td>
    <td rowspan="3">Backend through Proxy</td>
    <td>Player</td>
    <td>UUID</td>
    <td></td>
  </tr>
  <tr>
    <td>Inventory Type</td>
    <td>Byte</td>
    <td>0: Player Inventory, 1: Player Enderchest</td>
  </tr>
  <tr>
    <td>Inventory</td>
    <td>Inventory</td>
    <td></td>
  </tr>
</tbody>
</table>

**Forward Player Placeholders**
<table>
<thead>
  <tr>
    <th>Packet ID</th>
    <th>Bound To</th>
    <th colspan="2">Field Name</th>
    <th>Field Type</th>
    <th>Notes</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="4">0x05</td>
    <td rowspan="4">Backend through Proxy</td>
    <td colspan="2">Player</td>
    <td>UUID</td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">Size</td>
    <td>Int</td>
    <td>The size of the following array</td>
  </tr>
  <tr>
    <td rowspan="2">Array</td>
    <td>Placeholder</td>
    <td>String</td>
    <td></td>
  </tr>
  <tr>
    <td>Replace Text</td>
    <td>String</td>
    <td></td>
  </tr>
</tbody>
</table>

**Add Message Player Pair**
<table>
<thead>
  <tr>
    <th>Packet ID</th>
    <th>Bound To</th>
    <th colspan="2">Field Name</th>
    <th>Field Type</th>
    <th>Notes</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2">0x06</td>
    <td rowspan="2">Backend through Proxy</td>
    <td colspan="2">Message</td>
    <td>String</td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">Player</td>
    <td>UUID</td>
    <td></td>
  </tr>
</tbody>
</table>

**Add Player Command Match**
<table>
<thead>
  <tr>
    <th>Packet ID</th>
    <th>Bound To</th>
    <th>Field Name</th>
    <th>Field Type</th>
    <th>Notes</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="3">0x07</td>
    <td rowspan="3">Backend through Proxy</td>
    <td>Player</td>
    <td>UUID</td>
    <td></td>
  </tr>
  <tr>
    <td>Placeholder</td>
    <td>String</td>
    <td></td>
  </tr>
  <tr>
    <td>UUID Match</td>
    <td>String</td>
    <td></td>
  </tr>
</tbody>
</table>

**Respond Processed Message**
<table>
<thead>
  <tr>
    <th>Packet ID</th>
    <th>Bound To</th>
    <th>Field Name</th>
    <th>Field Type</th>
    <th>Notes</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2">0x08</td>
    <td rowspan="2">Backend through Proxy</td>
    <td>Player</td>
    <td>UUID</td>
    <td></td>
  </tr>
  <tr>
    <td>Chat Component</td>
    <td>String</td>
    <td>The chat component as json</td>
  </tr>
</tbody>
</table>


**Reload Bungeecord InteractiveChat Config**
|Packet ID|Bound To|Field Name|Field Type|Notes|
|---|---|---|---|---|
|0x09|Backend through Proxy|*(No Fields)*|||

**WIP**