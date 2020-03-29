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

<table>
<tr>
<th>Packets</th>
</tr>
<tr><td><a href="#begincharacterselection">BeginCharacterSelection</a></td></tr>
</table>

---

## BeginCharacterSelection

Transitions the client to the character selection screen after authentication.

<table>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>FamilyName</td>
<td>string</td>
<td>The family name that is associated with the account.</td>
</tr>
<tr>
<td>HasCharacters</td>
<td>bool</td>
<td>True, if there are characters already for this account.</td>
</tr>
<tr>
<td>UserId</td>
<td>int</td>
<td>The account id of the user.</td>
</tr>
<tr>
<td>EnabledRaces</td>
<td>tuple of ints</td>
<td>The ids of the races that are enabled, so characters can be created with those races.</td>
</tr>
<tr>
<td>CanSkipBootcamp </td>
<td>bool</td>
<td>The bootcamp can be skipped.</td>
</tr>
</table>

***

# Entering the world
These packets are responsible to enter the selected character into the world.

***

# DEV: Example empty table for copy pasting to create new packet tables
<table>
<tr>
<th colspan="3">DummyExamplePacket</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>field1</td>
<td>int</td>
<td>dummy description</td>
</tr>
</table>