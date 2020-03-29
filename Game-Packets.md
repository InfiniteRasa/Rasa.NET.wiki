Game packets are sent and received inside Protocol Packets, namely:
* CallMethodMessage: Server to client comunication
* CallServerMethodMessage: Client to server communication

The packets contain a marshalled python object: a tuple with the actual data inside that.

<table>
<tr><th>Packet groups</th></tr>
<tr><td><a href="#character-selection">Character Selection</a></td></tr>
<tr><td><a href="#entering-the-world">Entering the world</a></td></tr>
</table>

***

# Character selection
The character selection if the first step in logging in to the game, after the client authenticated itself.

# Entering the world
These packets are responsible to enter the selected character into the world.