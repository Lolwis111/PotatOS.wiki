# Documentation of PotatOS

# memory map

<table border="1">

<tbody>

<tr>

<th>address</th>

<th>size</th>

<th>usage</th>

<th>description</th>

</tr>

<tr>

<td>0x00000</td>

<td>1024 Byte</td>

<td>unusable</td>

<td>interupt vector table</td>

</tr>

<tr>

<td>0x00500</td>

<td>1 Byte</td>

<td>read only</td>

<td>The current color attribute byte is saved here.</td>

</tr>

<tr>

<td>0x00501</td>

<td>2 Byte</td>

<td>read only</td>

<td>The return code of the last execution is saved here.</td>

</tr>

<tr>

<td>0x00503</td>

<td>2 Byte</td>

<td>read only</td>

<td>This word saves the current length of the path.</td>

</tr>

<tr>

<td>0x00505</td>

<td>1024 Byte</td>

<td>read only</td>

<td>The current path is saved here.</td>

</tr>

<tr>

<td>0x01000</td>

<td>12288 Byte</td>

<td>unusable</td>

<td>system.sys gets loaded here. It provides all the system calls and should therefor not be overriden.</td>

</tr>

<tr>

<td>0x04000</td>

<td>8 KiByte</td>

<td>unusable</td>

<td>directory cache. A copy of the current working directory gets loaded here for quick access. Gets overriden everytime a the directory is changed.</td>

</tr>

<tr>

<td>0x06000</td>

<td>8 KiByte</td>

<td>unusable</td>

<td>The file allocation table of the current drive gets loaded here. Is required to allow for file and directories to be read.</td>

</tr>

<tr>

<td>0x08000</td>

<td>4 KiByte</td>

<td>read only</td>

<td>strings.sys gets loaded here to allow for language specific error messages etc. Can be accessed by language.asm.</td>

</tr>

<tr>

<td>0x09000</td>

<td>700 KiByte</td>

<td>free for use</td>

<td>A user programm gets loaded at address 0x09000. The programm has then guaranteed access to the space from 0x9000 up to 0xB8000 without destroying the kernel.</td>

</tr>

<tr>

<td>0xB8000</td>

<td>4096 Byte</td>

<td>special usage</td>

<td>Represents the videobuffer for text mode. Everything written to this area is displayed on the screen. The format is:  
[ even byte | odd byte ]  
[ ascii char | color attr. ]</td>

</tr>

<tr>

<td>0xB8FA0</td>

<td>???</td>

<td>undefined</td>

<td>Could be available for use. But BIOSes might put CMOS data or mappings here. If A20 Gate is enabled, this could range up to 0xFFFFF. Probe and use at your own risk.</td>

</tr>

</tbody>

</table>