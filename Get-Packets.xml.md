This is a tutorial for finding the updated packet ID's. I haven't seen one for this purpose here so I figured I'd try to pitch in.

### First: 
Download and compile RABCDAsm: https://github.com/CyberShadow/RABCDAsm   

### Second: 
Run abcexport on your rotmg.swf (I'm assuming you have abcexport and rotmg.swf in the current directory):   
`./abcexport ./rotmg.swf`   
Run rabcdasm on the rotmg-0.abc file:   
`./rabcdasm ./rotmg-0.abc`   

### Third:    
Navigate into the folder, rotmg-0 created by rabcdasm.   
rotmg-0/kabam/rotmg/messaging/impl   

### Fourth:    
Open GameServerConnection.class.asasm and search for the string "kabam.rotmg.messaging.impl:GameServerConnection/class/init".     
Below it you will find the packet ID and corresponding packet name:   
![](https://i.imgur.com/P2nClp5.png)   

### Fifth:    
You can use this regex I built on www.regexr.com along with the list function to format a packets.xml file:    
Regex:    
`, "(.+)".\n.*?([0-9]+)`    
List formatting:    
`<Packet>\n  <PacketName>$1</PacketName>\n  <PacketID>$2</PacketID>\n</Packet>\n`    

![](https://i.imgur.com/p0k0qEM.png)    

Now paste the output from the list function into a packets.xml file.   
Add `<Packets>` at the beginning and a closing `</Packets>` at the end.   
Enjoy your updated packets, and maybe poke around in the decompiled client?   