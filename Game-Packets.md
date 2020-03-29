# Game packets
Game packets are sent and received inside Protocol Packets, namely:
* CallMethodMessage: Server to client comunication
* CallServerMethodMessage: Client to server communication

The packets contain a marshalled python object: a tuple with the actual data inside that.

<table>
<thead>
<tr>
<th>Packet groups</th>
</tr>
</thead>
<tbody>
<tr>
<td>[Character selection](https://github.com/InfiniteRasa/Rasa.NET/wiki/Packets#character-selection)</td>
</tr>
</tbody>
</table>

## Character selection