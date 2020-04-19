Game packets are sent and received inside Protocol Packets, namely:
* CallMethodMessage: Server to client comunication
* CallServerMethodMessage: Client to server communication

The packets contain a marshalled python object: a tuple with the actual data inside that.
# Packet groups by usage
<table>
<tr><th>Packet groups</th></tr>
<tr><td><a href="#character-selection">Character Selection</a></td></tr>
<tr><td><a href="#entering-the-world">Entering the world</a></td></tr>
</table>

# Packet groups by origin
<table>
<tr><td><a href="#auctionhouse-packets">AuctionHouse Packets</a></td></tr>
<tr><td><a href="#clan-packets">Clan Packets</a></td></tr>
<tr><td><a href="#client-packets">Client Packets</a></td></tr>
<tr><td><a href="#communicator-packets">Communicator Packets</a></td></tr>
<tr><td><a href="#mapstate-packets">MapState Packets</a></td></tr>
<tr><td><a href="#missionlog-packets">MissionLog Packets</a></td></tr>
<tr><td><a href="#party-packets">Party Packets</a></td></tr>
</table>

***

# Character selection
[<< Back to Packet groups by usage](#Packet-groups-by-usage)
+ The character selection if the first step in logging in to the game, after the client authenticated itself.
<table>
<tr>
<th>Packets</th>
</tr>
<tr><td><a href="#begincharacterselection">BeginCharacterSelection</a></td></tr>
<tr><td><a href="#charactercreatesuccess">CharacterCreateSuccess</a></td></tr>
<tr><td><a href="#characterdeletesuccess">CharacterDeleteSuccess</a></td></tr>
<tr><td><a href="#characterinfo"><font color="red">CharacterInfo</font></a></td></tr>
<tr><td><a href="#createphysicalentity">CreatePhysicalEntity</a></td></tr>
<tr><td><a href="#deletecharacterfailed">DeleteCharacterFailed</a></td></tr>
<tr><td><a href="#generatedcharactername">GeneratedCharacterName</a></td></tr>
<tr><td><a href="#generatedfamilyname">GeneratedFamilyName</a></td></tr>
<tr><td><a href="#usercreationfailedpacket">UserCreationFailedPacket</a></td></tr>
</table>

***

# Entering the world
[<< Back to Packet groups by usage](#Packet-groups-by-usage)
+ These packets are responsible to enter the selected character into the world.
<table>
<tr>
<th>Packets</th>
</tr>
<tr><td><a href="#prewonkavate">PreWonkavate</a></td></tr>
<tr><td><a href="#setisgm">SetIsGM</a></td></tr>
<tr><td><a href="#wonkavate"><font color ="red">Wonkavate</font></a></td></tr>
</table>

***

# AuctionHouse Packets
[<< Back to Packet groups by origin](#Packet-groups-by-origin)
+ These packets are used in AuctionHouse 
+ total 12 packet's
<table>
<tr>
<th>AuctionHouse Packets</th>
</tr>
<tr><td><a href="#auctionbuyoutfailed">AuctionBuyoutFailed</a></td></tr>
<tr><td><a href="#auctionbuyoutsuccess">AuctionBuyoutSuccess</a></td></tr>
<tr><td><a href="#auctioncreationfailed">AuctionCreationFailed</a></td></tr>
<tr><td><a href="#auctioncreationsuccess">AuctionCreationSuccess</a></td></tr>
<tr><td><a href="#auctionexpired">AuctionExpired</a></td></tr>
<tr><td><a href="#auctionsold">AuctionSold</a></td></tr>
<tr><td><a href="#auctionstatusfailed">AuctionStatusFailed</a></td></tr>
<tr><td><a href="#auctionstatussuccess">AuctionStatusSuccess</a></td></tr>
<tr><td><a href="#cancelauctionfailed">CancelAuctionFailed</a></td></tr>
<tr><td><a href="#cancelauctionsuccess">CancelAuctionSuccess</a></td></tr>
<tr><td><a href="#queryfailed">QueryFailed</a></td></tr>
<tr><td><a href="#querysuccess">QuerySuccess</a></td></tr>
</table>

---

## AuctionBuyoutFailed
AuctionBuyoutFailed is [AuctionHuose Packet](#auctionhouse-packets)
+ Inform the client that auction buyout faild for some reason.
<table>
<tr>
<th colspan="3">AuctionBuyoutFailed(itemId, playerMessageId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>itemId</td>
<td>int</td>
<td>Id of auctioned item.</td>
</tr>
<tr>
<td>playerMessageId</td>
<td>int</td>
<td>Id of client message.</td>
</tr>
</table>

---

## AuctionBuyoutSuccess
AuctionBuyoutFailed is [AuctionHuose Packet](#auctionhouse-packets)
+ Inform the client that auction buyout was successful.
<table>
<tr>
<th colspan="3">AuctionBuyoutSuccess(itemId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>itemId</td>
<td>int</td>
<td>Id of auctioned item.</td>
</tr>
</table>


---

## AuctionCreationFailed
AuctionBuyoutFailed is [AuctionHuose Packet](#auctionhouse-packets)
+ Inform the client that auction creation was faild for some reason.
<table>
<tr>
<th colspan="3">AuctionCreationFailed(itemId, playerMessageId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>itemId</td>
<td>int</td>
<td>Id of auctioned item.</td>
</tr>
<td>playerMessageId</td>
<td>int</td>
<td>Id of client message.</td>
</tr>
</table>

---

## AuctionCreationSuccess(itemId)
AuctionBuyoutFailed is [AuctionHuose Packet](#auctionhouse-packets)
+ Inform the client that auction creation was successful.
<table>
<tr>
<th colspan="3">AuctionCreationSuccess(itemId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>itemId</td>
<td>int</td>
<td>Id of auctioned item.</td>
</tr>
</table>

---

## AuctionExpired
AuctionExpired is [AuctionHuose Packet](#auctionhouse-packets)
+ Inform the client that auction expired.
<table>
<tr>
<th colspan="3">AuctionExpired(itemId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>itemId</td>
<td>int</td>
<td>Id of auctioned item.</td>
</tr>
</table>

---

## AuctionSold
AuctionSold is [AuctionHuose Packet](#auctionhouse-packets)
+ Inform the client that auctioned item was sold.
<table>
<tr>
<th colspan="3">AuctionSold(itemId, price)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>itemId</td>
<td>int</td>
<td>Id of auctioned item.</td>
</tr>
<tr>
<td>price</td>
<td>int</td>
<td>Amount of money client will recive.</td>
</tr>
</table>

---

## AuctionStatusFailed
AuctionStatusFailed is [AuctionHuose Packet](#auctionhouse-packets)
+ Inform the client that auctioned item was sold.

+ <font color="red"><b>note: This methos is emtpy on client side, so we dont need to use it.</b></font>
<table>
<tr>
<th colspan="3">AuctionStatusFailed(playerMessageId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>playerMessageId</td>
<td>int</td>
<td>Id of player message.</td>
</tr>
</table>

---

## AuctionStatusSuccess
AuctionStatusSuccess is [AuctionHuose Packet](#auctionhouse-packets)
+ Inform the client that item or item's was successfuly auctioneted.
<table>
<tr>
<th colspan="3">AuctionStatusSuccess(itemList)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>itemList</td>
<td><font color ="red"><b>ToDo</b></font></td>
<td>Unknown.</td>
</tr>
</table>

---

## CancelAuctionFailed
CancelAuctionFailed is [AuctionHuose Packet](#auctionhouse-packets)
+ Inform the client that auction of auctioned item faild to be canceled for some reason.
<table>
<tr>
<th colspan="3">CancelAuctionFailed(itemId, playerMessageId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>itemId</td>
<td>int</td>
<td>Id of auctioned item.</td>
</tr>
<td>playerMessageId</td>
<td>int</td>
<td>Id of client message.</td>
</tr>
</table>

---

## CancelAuctionSuccess
CancelAuctionSuccess is [AuctionHuose Packet](#auctionhouse-packets)
+ Inform the client that auction of auctioned item was canceled successful.
<table>
<tr>
<th colspan="3">CancelAuctionSuccess(itemId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>itemId</td>
<td>int</td>
<td>Id of auctioned item.</td>
</tr>
</table>

---

## QueryFailed
QueryFailed is [AuctionHuose Packet](#auctionhouse-packets)
+ Inform the client that search for auctioned items faild for some reason.
<table>
<tr>
<th colspan="3">QueryFailed(playerMessageId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>playerMessageId</td>
<td>int</td>
<td>Id of client message.</td>
</tr>
</table>

---

## QuerySuccess
QuerySuccess is [AuctionHuose Packet](#auctionhouse-packets)
+ Inform the client that search for auctioned items was successful.
<table>
<tr>
<th colspan="3">QuerySuccess(dataList)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>dataList</td>
<td><font color="red"><b>ToDo</b></font></td>
<td>Unknown.</td>
</tr>
</table>

***

# Clan Packets
[<< Back to Packet groups by origin](#Packet-groups-by-origin)
+ These packets are used in clan manager.
<table>
<tr>
<th>Clan Packets</th>
</tr>
<tr><td><a href="#clancreated">ClanCreated</a></td></tr>
<tr><td><a href="#clandeleted">ClanDeleted</a></td></tr>
<tr><td><a href="#clandisbanded">ClanDisbanded</a></td></tr>
<tr><td><a href="#clanmembersrosterbegin">ClanMembersRosterBegin</a></td></tr>
<tr><td><a href="#clanmembersrosterend">ClanMembersRosterEnd</a></td></tr>
<tr><td><a href="#displayclanleaderinfo">DisplayClanLeaderInfo</a></td></tr>
<tr><td><a href="#displayclanmemberinfo">DisplayClanMemberInfo</a></td></tr>
<tr><td><a href="#displayclanmemberinfoheader">DisplayClanMemberInfoHeader</a></td></tr>
<tr><td><a href="#displayclanmessage">DisplayClanMessage</a></td></tr>
<tr><td><a href="#getpvpclanstatus">GetPvPClanStatus</a></td></tr>
<tr><td><a href="#invitetoclan">InviteToClan</a></td></tr>
<tr><td><a href="#playerjoinedclan">PlayerJoinedClan</a></td></tr>
<tr><td><a href="#playerleftclan">PlayerLeftClan</a></td></tr>
<tr><td><a href="#setclandata">SetClanData</a></td></tr>
<tr><td><a href="#setclanmemberdata">SetClanMemberData</a></td></tr>
</table>

---

## ClanCreated
ClanCreated is [Clan Packet](#clan-packets)
+ Inform the client that new clan is created, and client set the default rank titles for a clan.
<table>
<tr>
<th colspan="3">ClanCreated(clanId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>clanId</td>
<td>int</td>
<td>Unique id genereted by DB after new clan is inserted.</td>
</tr>
</table>

---

## ClanDeleted
ClanDeleted is <[Clan Packet](#clan-packets)
+ Inform the client that clan is disbanded and does not inform players.
<table>
<tr>
<th colspan="3">ClanDeleted(clanId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>clanId</td>
<td>int</td>
<td>Unique id genereted by DB after new clan is inserted.</td>
</tr>
</table>

---

## ClanDisbanded
ClanDisbanded is [Clan Packet](#clan-packets)
+ Inform the client that clan is disbanded, shows a message in the players chat and updates the clan UI
<table>
<tr>
<th colspan="3">ClanDisbanded(clanId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>clanId</td>
<td>int</td>
<td>Unique id genereted by DB after new clan is inserted.</td>
</tr>
</table>

---

## ClanMembersRosterBegin
ClanMembersRosterBegin is [Clan Packet](#clan-packets)
+ Inform the client that clan members roster started, and client wait for <a href="#setclanmemberdata">SetClanMemberData</a>
for every clan member. After packets are sended for every clan member we call <a href="#clanmembersrosterend">ClanMembersRosterEnd</a> packet
<table>
<tr>
<th colspan="3">ClanMembersRosterBegin(clanId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>clanId</td>
<td>int</td>
<td>Unique id genereted by DB after new clan is inserted.</td>
</tr>
</table>

---

## ClanMembersRosterEnd
ClanMembersRosterEnd is [Clan Packet](#clan-packets)
+ Inform the client that <a href="#setclanmemberdata">SetClanMemberData</a> is sent for every clan member and end the list.
<table>
<tr>
<th colspan="3">ClanMembersRosterEnd(clanId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>clanId</td>
<td>int</td>
<td>Unique id genereted by DB after new clan is inserted.</td>
</tr>
</table>

---

## DisplayClanLeaderInfo
DisplayClanLeaderInfo is [Clan Packet](#clan-packets)
+ Inform the client to set data about clan leader
<table>
<tr>
<th colspan="3">DisplayClanLeaderInfo(clanName, sname, sdata)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>clanName</td>
<td>string</td>
<td>Name of the clan</td>
</tr>
<tr>
<td>sname</td>
<td>string</td>
<td>Name of the clan leader</td>
</tr>
<tr>
<td>sdata</td>
<td>structure</td>
<td><a href="#clanmemberdata">ClanMemberData</a></td>
</tr>
</table>

---

## DisplayClanMemberInfo
DisplayClanMemberInfo is [Clan Packet](#clan-packets)
+ Inform the client to set data about clan member.
<table>
<tr>
<th colspan="3">DisplayClanMemberInfo(clanName, sname, sdata)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>clanName</td>
<td>string</td>
<td>Name of the clan</td>
</tr>
<tr>
<td>sname</td>
<td>string</td>
<td>Name of the clan leader</td>
</tr>
<tr>
<td>sdata</td>
<td>structure</td>
<td><a href="#clanmemberdata">ClanMemberData</a></td>
</tr>
</table>

---

## DisplayClanMemberInfoHeader
DisplayClanMemberInfoHeader is [Clan Packet](#clan-packets)
+ Inform the client to send chat message about user clan name and id
<table>
<tr>
<th colspan="3">DisplayClanMemberInfoHeader(clanName, clanId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>clanName</td>
<td>string</td>
<td>Name of the clan</td>
</tr>
<tr>
<td>clanId</td>
<td>int</td>
<td>Unique id genereted by DB after new clan is inserted.</td>
</tr>
</table>

---

## DisplayClanMessage
DisplayClanMessage is [Clan Packet](#clan-packets)
+ Inform the client to send chat message about user clan name and id
<table>
<tr>
<th colspan="3">DisplayClanMessage(DisplayClanMessage(msgId, args)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>msgId</td>
<td>int</td>
<td>Player mesaage id</td>
</tr>
<tr>
<td>args</td>
<td>dictionary< string, string></td>
<td>Dictionary of string key value pair</td>
</tr>
</table>

---

## GetPvPClanStatus
GetPvPClanStatus is [Clan Packet](#clan-packets)
+ Inform the client how much time has passed since player left last pvp clan.
<table>
<tr>
<th colspan="3">GetPvPClanStatus(pvpClanName, pvpTimeoutSeconds)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>pvpClanName</td>
<td>string</td>
<td>Clan name</td>
</tr>
<tr>
<td>pvpTimeoutSeconds</td>
<td>int</td>
<td>Time since player left last pvp clan till now.</td>
</tr>
</table>

---

## InviteToClan
InviteToClan is [Clan Packet](#clan-packets)
+ Inform the client that player is invited to new clan.
<table>
<tr>
<th colspan="3">InviteToClan(sname, sdata)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>sname</td>
<td>string</td>
<td>Clan name</td>
</tr>
<tr>
<td>sdata</td>
<td><a href="#claninvitedata">ClanInviteData</a></td>
<td>ClanInviteData structure</td>
</tr>
</table>

###### ClanInviteData
<table>
<tr>
<th colspan="3">ClanInviteData(inviterFamilyName, clanId, clanName, isPvP, invitedCharacterId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>inviterFamilyName</td>
<td>string</td>
<td>Family name of inviter</td>
</tr>
<tr>
<td>clanId</td>
<td>int</td>
<td>Unique id genereted by DB after new clan is inserted</td>
</tr>
<tr>
<td>clanName</td>
<td>string</td>
<td>Name of clan player is invited to.</td>
</tr>
<tr>
<td>isPvP</td>
<td>bool</td>
<td>PvP status of clan player is invited to.</td>
</tr>
<tr>
<td>invitedCharacterId</td>
<td>int</td>
<td>CharaterId of invited player.</td>
</tr>
</table>

---

## PlayerJoinedClan
PlayerJoinedClan is [Clan Packet](#clan-packets)
+ Inform the client that player joined clan.
<table>
<tr>
<th colspan="3">PlayerJoinedClan(sname, sdata)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>sname</td>
<td>string</td>
<td>Clan name</td>
</tr>
<tr>
<td>sdata</td>
<td><a href="#clanmemberdata">ClanMemberData</a></td>
<td>ClanMemberData structure</td>
</tr>
</table>

---

## PlayerLeftClan
PlayerLeftClan is [Clan Packet](#clan-packets)
+ Inform the client that player left clan or was kicked from clan.
<table>
<tr>
<th colspan="3">PlayerLeftClan(characterId, firstName, lastName, clanId, wasKicked)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>characterId</td>
<td>int</td>
<td>CharacterId of player</td>
</tr>
<tr>
<td>firstName</td>
<td>string</td>
<td>Player name.</td>
</tr>
<tr>
<td>lastName</td>
<td>string</td>
<td>Player family name.</td>
</tr>
<tr>
<td>clanId</td>
<td>int</td>
<td>Unique id genereted by DB after new clan is inserted.</td>
</tr>
<tr>
<td>wasKicked</td>
<td>bool</td>
<td>Was player kicked of he left guild.</td>
</tr>
</table>

---

## SetClanData
SetClanData is [Clan Packet](#clan-packets)
+ Inform the client about data releate to clan.
<table>
<tr>
<th colspan="3">SetClanData(sname, sdata)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>sname</td>
<td>string</td>
<td>CharacterId of player</td>
</tr>
<tr>
<td>sdata</td>
<td><a href="#clandata">ClanData</a></td>
<td>ClanData structure.</td>
</tr>
</table>

###### ClanData
<table>
<tr>
<th colspan="3">SetClanData(clanId, clanName, isPvP, rankTitles)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>clanId</td>
<td>id</td>
<td>Unique id genereted by DB after new clan is inserted</td>
</tr>
<tr>
<td>clanName</td>
<td>string</td>
<td>Clan name.</td>
</tr>
<tr>
<td>isPvP</td>
<td>bool</td>
<td>Is clan PvP or not.</td>
</tr>
<tr>
<td>RankTitles</td>
<td>dictionary< int, string></td>
<td>Client suport 4 guild ranks. RankTitles is dictionary of key = int (0,1,2,3) and value = string (custom made string as name of rank)</td>
</tr>
</table>

---

## SetClanMemberData
SetClanMemberData is [Clan Packet](#clan-packets)
+ Inform the client about data releate to clan member.
<table>
<tr>
<th colspan="3">SetClanMemberData(sname, sdata)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>sname</td>
<td>string</td>
<td>CharacterId of player</td>
</tr>
<tr>
<td>sdata</td>
<td><a href="#clanmemberdata">ClanMemberData</a></td>
<td>ClanMemberData structure.</td>
</tr>
</table>

###### ClanMemberData
<table>
<tr>
<th colspan="3">ClanMemberData(userId, characterId, characterName, familyName, clanId, level, contextId, rank, isOnline, isAfk, note)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>The account id of the user.</td>
</tr>
<tr>
<td>characterId</td>
<td>int</td>
<td>Is player unique id</td>
</tr>
<tr>
<td>characterName</td>
<td>string</td>
<td>Name of clan member</td>
</tr>
<tr>
<td>familyName</td>
<td>string</td>
<td>The family name that is associated with the account.</td>
</tr>
<tr>
<td>clanId</td>
<td>int</td>
<td>Unique id genereted by DB after new clan is inserted.</td>
</tr>
<tr>
<td>level</td>
<td>int</td>
<td>Current player level.</td>
</tr>
<td>contextId</td>
<td>int</td>
<td>Id of map where player is at the moment.</td>
</tr>
<tr>
<td>rank</td>
<td>int</td>
<td>Current player rank in clan.</td>
</tr>
<tr>
<td>isOnline</td>
<td>bool</td>
<td>Player online status.</td>
</tr>
<tr>
<td>isAfk</td>
<td>bool</td>
<td>Is player actice of AFK</td>
</tr>
<tr>
<td>note</td>
<td>string</td>
<td>Short note about player.</td>
</tr>
<tr>
</table>

# Client Packets
[<< Back to Packet groups by origin](#Packet-groups-by-origin)
+ These packets are client methods
<table>
<tr>
<th>Packets</th>
</tr>
<tr><td><a href="#ackping">AckPing</a></td></tr>
<tr><td><a href="#begincharacterselection">BeginCharacterSelection</a></td></tr>
<tr><td><a href="#beginteleport">BeginTeleport</a></td></tr>
<tr><td><a href="#charactercreatesuccess">CharacterCreateSuccess</a></td></tr>
<tr><td><a href="#characterdeletesuccess">CharacterDeleteSuccess</a></td></tr>
<tr><td><a href="#characteroptions">CharacterOptions</a></td></tr>
<tr><td><a href="#chooseinstancelist">ChooseInstanceList</a></td></tr>
<tr><td><a href="#createphysicalentity">CreatePhysicalEntity</a></td></tr>
<tr><td><a href="#customizationchoices">CustomizationChoices</a></td></tr>
<tr><td><a href="#deletecharacterfailed">DeleteCharacterFailed</a></td></tr>
<tr><td><a href="#destroyphysicalentity">DestroyPhysicalEntity</a></td></tr>
<tr><td><a href="#devrqswindow">DevRQSWindow</a></td></tr>
<tr><td><a href="#devstartmapack">DevStartMapAck</a></td></tr>
<tr><td><a href="#displaydestinationcontextnotification">DisplayDestinationContextNotification</a></td></tr>
<tr><td><a href="#displaymaperrors">DisplayMapErrors</a></td></tr>
<tr><td><a href="#displayplayernotification">DisplayPlayerNotification</a></td></tr>
<tr><td><a href="#displayplayertutorialnotification">DisplayPlayerTutorialNotification</a></td></tr>
<tr><td><a href="#displaysystemmessage">DisplaySystemMessage</a></td></tr>
<tr><td><a href="#enabledevcommands">EnableDevCommands</a></td></tr>
<tr><td><a href="#enteredwaypoint">EnteredWaypoint</a></td></tr>
<tr><td><a href="#exitedwaypoint">ExitedWaypoint</a></td></tr>
<tr><td><a href="#fatalerror">FatalError</a></td></tr>
<tr><td><a href="#generatedcharactername">GeneratedCharacterName</a></td></tr>
<tr><td><a href="#generatedfamilyname">GeneratedFamilyName</a></td></tr>
<tr><td><a href="#gmgotomapack">GmGotoMapAck</a></td></tr>
<tr><td><a href="#gmgotostartgroupack">GmGotoStartGroupAck</a></td></tr>
<tr><td><a href="#gmkillmapack">GmKillMapAck</a></td></tr>
<tr><td><a href="#gmshowusermissionsack">GmShowUserMissionsAck</a></td></tr>
<tr><td><a href="#gotloot">GotLoot</a></td></tr>
<tr><td><a href="#inventorydisabled">InventoryDisabled</a></td></tr>
<tr><td><a href="#logouttimeremaining">LogoutTimeRemaining</a></td></tr>
<tr><td><a href="#nonfatalerror">NonFatalError</a></td></tr>
<tr><td><a href="#notification">Notification</a></td></tr>
<tr><td><a href="#playtutorialaudio">PlayTutorialAudio</a></td></tr>
<tr><td><a href="#prewonkavate">PreWonkavate</a></td></tr>
<tr><td><a href="#qagivemissionack">QAGiveMissionAck</a></td></tr>
<tr><td><a href="#requestmovementblock">RequestMovementBlock</a></td></tr>
<tr><td><a href="#reviverequestinfo">ReviveRequestInfo</a></td></tr>
<tr><td><a href="#runcamerascript">RunCameraScript</a></td></tr>
<tr><td><a href="#salarypaid">SalaryPaid</a></td></tr>
<tr><td><a href="#servercollisiondata">ServerCollisionData</a></td></tr>
<tr><td><a href="#serverperformancemetrics">ServerPerformanceMetrics</a></td></tr>
<tr><td><a href="#setcontrolledactorid">SetControlledActorId</a></td></tr>
<tr><td><a href="#setcurrentcontextid">SetCurrentContextId</a></td></tr>
<tr><td><a href="#setiscontextowner">SetIsContextOwner</a></td></tr>
<tr><td><a href="#setisgm">SetIsGm</a></td></tr>
<tr><td><a href="#setkillstreak">SetKillStreak</a></td></tr>
<tr><td><a href="#starttrackingscriptableclientevent">StartTrackingScriptableClientEvent</a></td></tr>
<tr><td><a href="#stoptrackingscriptableclientevent">StopTrackingScriptableClientEvent</a></td></tr>
<tr><td><a href="#unrequestmovementblock">UnrequestMovementBlock</a></td></tr>
<tr><td><a href="#updatephysicalentity">UpdatePhysicalEntity</a></td></tr>
<tr><td><a href="#usercreationfailed">UserCreationFailed</a></td></tr>
<tr><td><a href="#useroptions">UserOptions</a></td></tr>
</table>

---

## AckPing
AckPing is [Client Packet](#client-packets)
+ Measures ping between client and server
<table>
<tr>
<th colspan="3">AckPing(clientTime)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>clientTime</td>
<td>double</td>
<td>Current time.</td>
</tr>
</table>

---

## BeginCharacterSelection
BeginCharacterSelection is [Client Packet](#client-packets) and used in [Character Selection](#character-selection)
+ Transitions the client to the character selection screen after authentication.
<table>
<tr>
<th colspan="3">BeginCharacterSelection(familyName, hasCharacters, userId, raceList, canSkipBootcamp)</th>
</tr>
<tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td><a href="https://github.com/InfiniteRasa/Rasa.NET/wiki/Game-DB-Tables#account">familyName</a></td>
<td>string</td>
<td>The family name that is associated with the account.</td>
</tr>
<tr>
<td>hasCharacters</td>
<td>bool</td>
<td>True, if there are characters already for this account.</td>
</tr>
<tr>
<td><a href="https://github.com/InfiniteRasa/Rasa.NET/wiki/Game-DB-Tables#account">userId</a></td>
<td>int</td>
<td>The account id of the user.</td>
</tr>
<tr>
<td>enabledRaces</td>
<td>list< int></td>
<td>The ids of the races that are enabled, so characters can be created with those races.</td>
</tr>
<tr>
<td> [setup guide](Game-DB-Tables#dev-copiable-empty-table-for-database)</td>
<td>bool</td>
<td>The bootcamp can be skipped.</td>
</tr>
</table>

---

## BeginTeleport
BeginTeleport is [Client Packet](#client-packets)
+ Inform the client that character teleportation sequence is started
<table>
<tr>
<th>BeginTeleport()</th>
</tr>
<tr>
<th>BeginTeleport have 0 arguments</th>
</tr>
</table>

---
## CharacterCreateSuccess
CharacterCreateSuccess is [Client Packet](#client-packets) and used in [Character Selection](#character-selection)
+ Confirm that character was created successfully
<table>
<tr>
<th colspan="3">CharacterCreateSuccess(slotNum, familyName)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>slotNum</td>
<td>int</td>
<td>Slot Id where character is.</td>
</tr>
<tr>
<td>familyName</td>
<td>string</td>
<td>The family name that is associated with the account.</td>
</tr>
</table>

---


## CharacterDeleteSuccess
CharacterDeleteSuccess is [Client Packet](#client-packets) and used in [Character Selection](#character-selection)
+ Inform the client does account still have character's or not
<table>
<tr>
<th colspan="3">CharacterDeleteSuccess(hasCharacters)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>hasCharacters</td>
<td>bool</td>
<td>False if last charater is deleted, else true.</td>
</tr>
</table>

---

## CharacterOptions
CharacterOptions is [Client Packet](#client-packets)
+ Inform the client about character saved options
<table>
<tr>
<th colspan="3">CharacterOptions(optionsList)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>optionsList</td>
<td>list< <a href="#options">options</a>></td>
<td>List of option structure</td>
</tr>
</table>

###### Options
<table>
<tr>
<th colspan="3">Option(optionId, unicodeValueString)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>optionId</td>
<td>int</td>
<td>Id of option.</td>
</tr>
<tr>
<td>unicodeValueString</td>
<td>string</td>
<td> Option value.</td>
</tr>
</table>

---

## ChooseInstanceList
ChooseInstanceList is [Client Packet](#client-packets)
+ Inform the client about available instances
<table>
<tr>
<th colspan="3">ChooseInstanceList(instances)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>instances</td>
<td>list< int></td>
<td>List of instances id's.</td>
</tr>
</table>

---

## CreatePhysicalEntity
CreatePhysicalEntity is [Client Packet](#client-packets) and used in [Character Selection](#character-selection)
+ Informs the client to create a physical entity using the given information.
The entityId and classId parameters are required for the client entity
manager's CreateEntity method.  The entityData parameter is a list of tuples
of the form (methodName, methodArgs).  The methodName is transformed into
Recv_ + methodName before calling it on the entity.
<table>
<tr>
<th colspan="3">CreatePhysicalEntity(entityId, classId, entityData)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>entityId</td>
<td>ulong</td>
<td>Unique Id generated by server for every entity in game.</td>
</tr>
<tr>
<td>classId</td>
<td>int</td>
<td>Id of entity class.</td>
</tr>
<tr>
<td>entityData</td>
<td>list< <a href="#entitydata">EntityData</a>></td>
<td>List of entityData structure's. These packets will be called on the newly created entity. It behaves the same as if we've sent them separately. Order matters</td>
</tr>
</table>

###### EntityData
<table>
<tr>
<th colspan="3">EntityData(methodId, packet)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>methodId</td>
<td>int</td>
<td>Id of method we wana call.</td>
</tr>
<tr>
<td>packet</td>
<td>PythonPacket</td>
<td>Precreated python packet.</td>
</tr>
</table>

---

## CustomizationChoices
CustomizationChoices is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">CustomizationChoices(entityId, choices)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>entityId</td>
<td>ulong</td>
<td>Unique id generated by server for every entity in game.</td>
</tr>
<tr>
<td>choices</td>
<td>ToDo</td>
<td>Unknown</td>
</tr>
</table>

---

## DeleteCharacterFailed
DeleteCharacterFailed is [Client Packet](#client-packets) and used in [Character Selection](#character-selection)
+ info ToDo
<table>
<tr>
<th colspan="3">DeleteCharacterFailed()</th>
</tr>
<tr>
<th colspan="3">0 arguments</th>
</tr>
</table>

---

## DestroyPhysicalEntity
DestroyPhysicalEntity is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">DestroyPhysicalEntity(entityId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>entityId</td>
<td>ulong</td>
<td>Unique id generated by server for every entity in game.</td>
</tr>
</table>

---

## DevRQSWindow
DevRQSWindow is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">DevRQSWindow()</th>
</tr>
<tr>
<th colspan="3">0 arguments</th>
</tr>
</table>

---

## DevStartMapAck
DevStartMapAck is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">DevStartMapAck(contextIdList)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>contextIdList</td>
<td>list< int></td>
<td>List of available mapContextId's.</td>
</tr>
</table>

---

## DisplayDestinationContextNotification
DisplayDestinationContextNotification is [Client Packet](#client-packets)

+ info ToDo
<table>
<tr>
<th colspan="3">DisplayDestinationContextNotification(contextId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>contextId</td>
<td>int</td>
<td>Id of destination mapContext</td>
</tr>
</table>

---

## DisplayMapErrors
DisplayMapErrors is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">DisplayMapErrors(errorList)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>errorList</td>
<td>list< string></td>
<td>ToDo</td>
</tr>
</table>

---

## DisplayPlayerNotification
DisplayPlayerNotification is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">DisplayPlayerNotification(notificationTypeId, msgId, args = { })</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>notificationTypeId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>msgId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>args</td>
<td>dictionary< string, string></td>
<td>ToDo</td>
</tr>
</table>

---

## DisplayPlayerTutorialNotification
DisplayPlayerTutorialNotification is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">DisplayPlayerTutorialNotification(tutorialId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>tutorialId</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## DisplaySystemMessage
DisplaySystemMessage is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">DisplaySystemMessage(msgId, args = { }, filterId = _clientmessagefilter.SYSTEM_GENERAL))</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>msgId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>args</td>
<td>dictionary< string, string></td>
<td>ToDo</td>
</tr>
<tr>
<td>filterId</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## EnableDevCommands
EnableDevCommands is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">EnableDevCommands()</th>
</tr>
<tr>
<th colspan="3">0 arguments</th>
</tr>
</table>

---

## EnteredWaypoint
EnteredWaypoint is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">EnteredWaypoint(currentMapId, gameContextId, mapWaypointInfoList, tempWormholes, waypointTypeId, currentWaypointId = None)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>currentMapId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>gameContextId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>mapWaypointInfoList</td>
<td>list< <a href="#mapwaypointinfo">MapWaypointInfo</a>></td>
<td>ToDo</td>
</tr>
<tr>
<td>tempWormholes</td>
<td>list< <a href="#tempwormholes">TempWormholes</a>></td>
<td>ToDo</td>
</tr>
<tr>
<td>waypointTypeId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>currentWaypointId</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>


###### MapWaypointInfo
<table>
<tr>
<th colspan="3">MapWaypointInfo(gameContextId, mapInstanceList, waypoints)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>gameContextId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>mapInstanceList</td>
<td>list< int></td>
<td>ToDo</td>
</tr>
<tr>
<td>waypoints</td>
<td>list< <a href="#waypoints">Waypoints</a>></td>
<td>ToDo</td>
</tr>
</table>

###### TempWormholes
<table>
<tr>
<th colspan="3">TempWormholes(wormholeId, pos, ownername)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>wormholeId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>pos</td>
<td>structure</td>
<td><a href="#pos">Pos</a></td>
</tr>
<tr>
<td>ownername</td>
<td>string</td>
<td>ToDo</td>
</tr>
</table>

###### Waypoints
<table>
<tr>
<th colspan="3">Waypoints(waypointId, pos, contested)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>waypointId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>pos</td>
<td>structure</td>
<td><a href="#pos">Pos</a></td>
</tr>
<tr>
<td>contested</td>
<td>unknown</td>
<td>ToDo: it's bool probobly</td>
</tr>
</table>

###### Pos
<table>
<tr>
<th colspan="3">Pos(x, y, z)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>x</td>
<td>float</td>
<td>X coordination</td>
</tr>
<tr>
<td>y</td>
<td>float</td>
<td>Y coordination</td>
</tr>
<tr>
<td>z</td>
<td>float</td>
<td>Z coordination</td>
</tr>
</table>

---

## ExitedWaypoint
ExitedWaypoint is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">ExitedWaypoint()</th>
</tr>
<tr>
<th colspan="3">0 arguments.</th>
</tr>
<tr>
</table>

---

## FatalError
FatalError is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">FatalError(msgId, args = { })</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>msgId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>args</td>
<td>dictionary< string, string></td>
<td>ToDo</td>
</tr>
</table>

---

## GeneratedCharacterName
GeneratedCharacterName is [Client Packet](#client-packets) and used in [Character Selection](#character-selection)
+ info ToDo
<table>
<tr>
<th colspan="3">GeneratedCharacterName(name)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>ToDo</td>
</tr>
</table>

---

## GeneratedFamilyName
GeneratedFamilyName is [Client Packet](#client-packets) and used in [Character Selection](#character-selection)
+ info ToDo
<table>
<tr>
<th colspan="3">GeneratedFamilyName(name)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>ToDo</td>
</tr>
</table>

---

## GmGotoMapAck
GmGotoMapAck is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">GmGotoMapAck(mapList)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>mapList</td>
<td>list< int></td>
<td>ToDo</td>
</tr>
</table>

---

## GmGotoStartGroupAck
GmGotoStartGroupAck is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">GmGotoStartGroupAck(startGroups)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>startGroups</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
</table>

---

## GmKillMapAck
GmKillMapAck is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">GmKillMapAck(mapList)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>mapList</td>
<td>list< int></td>
<td>ToDo</td>
</tr>
</table>

---

## GmShowUserMissionsAck
GmShowUserMissionsAck is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">GmShowUserMissionsAck(userId, displayName, missionInfo)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>displayName</td>
<td>string</td>
<td>ToDo</td>
</tr>
<tr>
<td>missionInfo</td>
<td>dictionary< int, structure></td>
<td>MissionInfo{missionid, <a href="#missioninfo">missionInfo</a>}</td>
</tr>
</table>

---

## GotLoot
GotLoot is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">GotLoot(creatureEntityId, entityClassIdList, moneyAmount, creditType = _credittype.FUND)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>creatureEntityId</td>
<td>ulong</td>
<td>ToDo</td>
</tr>
<tr>
<td>entityClassIdList</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>moneyAmount</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>creditType</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
</table>

---

## InventoryDisabled
InventoryDisabled is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">InventoryDisabled(bDisabled)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>bDisabled</td>
<td>bool</td>
<td>ToDo</td>
</tr>
</table>

---

## LogoutTimeRemaining
LogoutTimeRemaining is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">LogoutTimeRemaining(timeRemaining)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>timeRemaining</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
</table>

---

## NonFatalError
NonFatalError is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">NonFatalError(msgId, args = { })</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>msgId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>args</td>
<td>dictionary< string, string></td>
<td>ToDo</td>
</tr>
</table>

---

## Notification
Notification is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">Notification(notificationId, notificationArgs)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>notificationId</th>
</tr>
<tr>
<td>notificationId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>notificationArgs</td>
<td>unknown</td>
<td>ToDO: could be dictionary< string, string></td>
</tr>
</table>

---

## PlayTutorialAudio
PlayTutorialAudio is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">PlayTutorialAudio(audioSetId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>notificationId</th>
</tr>
<tr>
<td>audioSetId</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## PreWonkavate
PreWonkavate is [Client Packet](#client-packets) and used in [Entering the world](#entering-the-world)
+ PreWonkavatePacket initialize loading screen

+ <font color="magenta">note: Client doesn't use wonkType, so we send 0 insted.</font>
<table>
<tr>
<th colspan="3">PreWonkavate(wonkType)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>wonkType</td>
<td>int</td>
<td><font color="red">Not used.</font></td>
</tr>
</table>

---

## QAGiveMissionAck
QAGiveMissionAck is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">QAGiveMissionAck(missionList)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionList</td>
<td>list< int></td>
<td><font color="red">Not used.</font></td>
</tr>
</table>

---

## RequestMovementBlock
RequestMovementBlock is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">RequestMovementBlock()</th>
</tr>
<tr>
<th colspan="3">0 arguments</th>
</tr>
</table>

---

## ReviveRequestInfo
ReviveRequestInfo is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">ReviveRequestInfo(reviveInfoTuple)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>reviveInfoTuple</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
</table>

---

## RunCameraScript
RunCameraScript is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">RunCameraScript(scriptId</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>scriptId</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## SalaryPaid
SalaryPaid is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">SalaryPaid(salaryAmount)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>salaryAmount</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## ServerCollisionData
ServerCollisionData is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">ServerCollisionData(collisionData)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>collisionData</td>
<td>list< <a href="#collisiondata">collisionData</a>></td>
<td>ToDo</td>
</tr>
</table>

###### CollisionData
<table>
<tr>
<th colspan="3">CollisionData(entityId, skeletonData, stateData)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>entityId</td>
<td>ulong</td>
<td>ToDo</td>
</tr>
<tr>
<td>skeletonData</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>stateData</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
</table>

---

## ServerPerformanceMetrics
ServerPerformanceMetrics is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">ServerPerformanceMetrics(avgLoopsPerSecond, peakLoopMs)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>avgLoopsPerSecond</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>peakLoopMs</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
</table>

---
## SetControlledActorId
SetControlledActorId is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">SetControlledActorId(actorId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>actorId</td>
<td>ulong</td>
<td>ToDo</td>
</tr>
</table>

---

## SetCurrentContextId
SetCurrentContextId is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">SetCurrentContextId(contextId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>contextId</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## SetIsContextOwner
SetIsContextOwner is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">SetIsContextOwner(isOwner)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>isOwner</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## SetIsGM
SetIsGM is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">SetIsGM(isGM)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>isGM</td>
<td>bool ??? or int</td>
<td>ToDo</td>
</tr>
</table>

---

## SetKillStreak
SetKillStreak is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">SetKillStreak(count)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>count</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---
## StartTrackingScriptableClientEvent
StartTrackingScriptableClientEvent is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">StartTrackingScriptableClientEvent(eventId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>eventId</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## StopTrackingScriptableClientEvent
StopTrackingScriptableClientEvent is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">StopTrackingScriptableClientEvent(eventId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>eventId</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## UnrequestMovementBlock
UnrequestMovementBlock is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">UnrequestMovementBlock()</th>
</tr>
<tr>
<th colspan="3">0 arguments()</th>
</tr>
</table>

---

## UpdatePhysicalEntity
UpdatePhysicalEntity is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">UpdatePhysicalEntity(entityId, entityData)</th>
</tr>
<tr>
<td>entityId</td>
<td>ulong</td>
<td>Unique Id generated by server for every entity in game.</td>
</tr>
<tr>
<td>entityData</td>
<td>list< <a href="#entitydata">EntityData</a>></td>
<td>List of entityData structure's. These packets will be called on the newly created entity. It behaves the same as if we've sent them separately. Order matters</td>
</tr>
</table>

---

## UserCreationFailed
UserCreationFailed is [Client Packet](#client-packets) and used in [Character Selection](#character-selection)
+ info ToDo
<table>
<tr>
<th colspan="3">UserCreationFailed(errorCode)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>errorCode</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---
## UserOptions
UserOptions is [Client Packet](#client-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">UserOptions(optionsList)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<td>optionsList</td>
<td>list< <a href="#options">options</a>></td>
<td>List of option structure</td>
</tr>
</table>

***

# Communicator packets
[<< Back to Packet groups by origin](#Packet-groups-by-origin)
+ The communicator is that part of the client in charge of the chat messages.
<table>
<tr>
<th>Packets</th>
</tr>
<tr><td><a href="#addfriendack">AddFriendAck</a></td></tr>
<tr><td><a href="#addignoreack">AddIgnoreAck</a></td></tr>
<tr><td><a href="#adminmessage">AdminMessage</a></td></tr>
<tr><td><a href="#channelchat">ChannelChat</a></td></tr>
<tr><td><a href="#chatchanneljoined">ChatChannelJoined</a></td></tr>
<tr><td><a href="#chatchannelleft">ChatChannelLeft</a></td></tr>
<tr><td><a href="#clanchat">ClanChat</a></td></tr>
<tr><td><a href="#clanleaderschat">ClanLeadersChat</a></td></tr>
<tr><td><a href="#displayclientmessage">DisplayClientMessage</a></td></tr>
<tr><td><a href="#emote">Emote</a></td></tr>
<tr><td><a href="#friendlist">FriendList</a></td></tr>
<tr><td><a href="#ignorelist">IgnoreList</a></td></tr>
<tr><td><a href="#loginok">LoginOk</a></td></tr>
<tr><td><a href="#partychat">PartyChat</a></td></tr>
<tr><td><a href="#playercountack">PlayerCountAck</a></td></tr>
<tr><td><a href="#playerlogin">PlayerLogin</a></td></tr>
<tr><td><a href="#playerlogout">PlayerLogout</a></td></tr>
<tr><td><a href="#previewmotd">PreviewMOTD</a></td></tr>
<tr><td><a href="#radialchat">RadialChat</a></td></tr>
<tr><td><a href="#removefriendack">RemoveFriendAck</a></td></tr>
<tr><td><a href="#removeignoreack">RemoveIgnoreAck</a></td></tr>
<tr><td><a href="#sendmotd">SendMOTD</a></td></tr>
<tr><td><a href="#shout">Shout</a></td></tr>
<tr><td><a href="#systemmessage">SystemMessage</a></td></tr>
<tr><td><a href="#whisper">Whisper</a></td></tr>
<tr><td><a href="#whisperack">WhisperAck</a></td></tr>
<tr><td><a href="#whisperfailack">WhisperFailAck</a></td></tr>
<tr><td><a href="#whisperself">WhisperSelf</a></td></tr>
<tr><td><a href="#whoack">WhoAck</a></td></tr>
<tr><td><a href="#whofailack">WhoFailAck</a></td></tr>
</table>

---

## AddFriendAck

AddFriendAck is [Communicator Packet](#communicator-packets)
+ Informs the client that new friend added successfuly or not
<table>
<tr>
<th colspan="3">AddFriendAck(friendName, success)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>friendName</td>
<td>string</td>
<td>Name of new friend</td>
</tr>
<tr>
<td>success</td>
<td>bool</td>
<td>Add friend true or false</td>
</tr>
</table>

---

## AdminMessage
AdminMessage is [Communicator Packet](#communicator-packets)
+ Send mesage to client with "ADMIN MESSAGE" prefix.
+ Different filterId send message to different cannels and in different color's.
<table>
<tr>
<th colspan="3">AdminMessage(msg, filterId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>msg</td>
<td>string</td>
<td>Text message from user.</td>
</tr>
<tr>
<td>filterId</td>
<td>int</td>
<td>Id of message filter.</td>
</tr>
</table>


---

## ChannelChat
ChannelChat is [Communicator Packet](#communicator-packets)
+ ChannelChat is used for both "client to server" and "server to client" communication.
+ ChannelChat packet send message to specific channel (general, trade , LFG , etc)
<table>
<tr>
<th colspan="3">ChannelChat(sender, channelInfo, msg)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>sender</td>
<td>string</td>
<td>Player name.</td>
</tr>
<tr>
<td>channelInfo</td>
<td><a href="#channelinfo">ChannelInfo</a></td>
<td>ChannelInfo is structure.</td>
</tr>
<tr>
<td>filterId</td>
<td>int</td>
<td>Id of message filter.</td>
</tr>
</table>

###### ChannelInfo
<table>
<tr>
<th colspan="3">ChannelInfo(channelId, mapEntityId, mapContextId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>channelId</td>
<td>int</td>
<td>Id of channel where message is sent</td>
</tr>
<tr>
<td>mapEntityId</td>
<td>int</td>
<td>Id of player who is sending message.</td>
</tr>
<tr>
<td>mapContextId</td>
<td>int</td>
<td>Id of map.</td>
</tr>
</table>

---

## ChatChannelJoined
ChatChannelJoined is [Communicator Packet](#communicator-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">ChatChannelJoined(channelId, mapEntityId = None, gameContextId = None)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>channelId</td>
<td>int</td>
<td>Id of chatChannel.</td>
</tr>
<tr>
<td>mapEntityId</td>
<td>int</td>
<td>Player entety id.</td>
</tr>
<tr>
<td>gameContextId</td>
<td>int</td>
<td>Id of message filter.</td>
</tr>
</table>

---

## ChatChannelLeft
ChatChannelLeft is [Communicator Packet](#communicator-packets)
+ info ToDo


+ <font color="magenta">note: Client doesn't use mapEntityId and gameContextId, and they are set by default to none, so we can send only 1 argument.</font>
<table>
<tr>
<th colspan="3">ChatChannelLeft(channelId, mapEntityId = None, gameContextId = None)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>channelId</td>
<td>int</td>
<td>Id of chatChannel.</td>
</tr>
<tr>
<td>mapEntityId</td>
<td>int</td>
<td><font color="red">not used</font></td>
</tr>
<tr>
<td>gameContextId</td>
<td>int</td>
<td><font color="red">not used</font></td>
</tr>
</table>

***

# MapState Packets
[<< Back to Packet groups by origin](#Packet-groups-by-origin)
<table>
<tr><th>MapState Packets</th></tr>
<tr><td><a href="#mapmarkerinfo">MapMarkerInfo</a></td></tr>
<tr><td><a href="#updatemapmarker">UpdateMapMarker</a></td></tr>
</table>

## MapMarkerInfo
MapMarkerInfo is [MapState Packet](#mapstate-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">MapMarkerInfo(mapMarkers)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>mapMarkers</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
</table>

---

## UpdateMapMarker
UpdateMapMarker is [MapState Packet](#mapstate-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">UpdateMapMarker(channelId, mapEntityId = None, gameContextId = None)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>channelId</td>
<td>int</td>
<td>Id of chatChannel.</td>
</tr>
<tr>
<td>mapEntityId</td>
<td>int</td>
<td>Player entety id.</td>
</tr>
<tr>
<td>gameContextId</td>
<td>int</td>
<td>Id of message filter.</td>
</tr>
</table>

***

# MissionLog Packets
[<< Back to Packet groups by origin](#Packet-groups-by-origin)
+ These packets are used in MissionLog
+ total 16 packet's
<table>
<tr>
<th>AuctionHouse Packets</th>
</tr>
<tr><td><a href="#dispenseradiomission">DispenseRadioMission</a></td></tr>
<tr><td><a href="#dispensesharedmission">DispenseSharedMission</a></td></tr>
<tr><td><a href="#missioncleared">MissionCleared</a></td></tr>
<tr><td><a href="#missioncompleteable">MissionCompleteable</a></td></tr>
<tr><td><a href="#missioncompleted">MissionCompleted</a></td></tr>
<tr><td><a href="#missiondiscarded">MissionDiscarded</a></td></tr>
<tr><td><a href="#missiongained">MissionGained</a></td></tr>
<tr><td><a href="#missionfailed">MissionFailed</a></td></tr>
<tr><td><a href="#missionrewarded">MissionRewarded</a></td></tr>
<tr><td><a href="#missionstatusinfo">MissionStatusInfo</a></td></tr>
<tr><td><a href="#objectiveactivated">ObjectiveActivated</a></td></tr>
<tr><td><a href="#objectivecompleted">ObjectiveCompleted</a></td></tr>
<tr><td><a href="#objectivefailed">ObjectiveFailed</a></td></tr>
<tr><td><a href="#objectiverevealed">ObjectiveRevealed</a></td></tr>
<tr><td><a href="#updateobjectivecounter">UpdateObjectiveCounter</a></td></tr>
<tr><td><a href="#updateobjectiveitemcounter">UpdateObjectiveItemCounter</a></td></tr>
</table>

## DispenseRadioMission
+ DispenseRadioMission is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">DispenseRadioMission(self, missionId, missionInfo, bForceDialog)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
<tr>
<td>missionInfo</td>
<td>structure</td>
<td><a href="#missioninfo">MissionInfo</a></td>
</tr>
<tr>
<td>bForceDialog</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

###### MissionInfo
<table>
<tr>
<th colspan="3">MissionInfo(missionStatus, bCompleteable, constantData, changeTime, objectiveList)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionStatus</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>bCompleteable</td>
<td>bool</td>
<td>ToDo</td>
</tr>
<tr>
<td>constantData</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>changeTime</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>objectiveList</td>
<td>list< <a href="#objective">objective</a>></td>
<td>ToDo</td>
</tr>
</table>

###### Objective
<table>
<tr>
<th colspan="3">Objective(objectiveId, objectiveStatus, ordinal, timeRemaining, counterDict, itemCounters, isRequired, indicatorList)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>objectiveId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>objectiveStatus</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>ordinal</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>timeRemaining</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>counterDict</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>itemCounters</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>isRequired</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>indicatorList</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
</table>

---

## DispenseSharedMission
+ DispenseSharedMission is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">DispenseSharedMission(self, actorId, missionId, missionInfo)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>actorId</td>
<td>ulong</td>
<td>ToDo</td>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
<tr>
<td>missionInfo</td>
<td>structure</td>
<td><a href="#missioninfo">MissionInfo</a></td>
</tr>
</table>

---

## MissionCleared
+ MissionCleared is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">MissionCleared(self, missionId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
</table>

---

## MissionCompleteable
+ MissionCompleteable is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">MissionCompleteable(self, missionId, bCompleteable)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
<tr>
<td>bCompleteable</td>
<td>bool</td>
<td>ToDo</td>
</tr>
</table>

---

## MissionCompleted
+ MissionCompleted is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">MissionCompleted(self, missionId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
</table>

---

## MissionDiscarded
+ MissionDiscarded is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">MissionDiscarded(self, missionId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
</table>

---

## MissionGained
+ MissionGained is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">MissionGained(self, missionId, missionInfo)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
<tr>
<td>missionInfo</td>
<td>structure</td>
<td><a href="#missioninfo">MissionInfo</a></td>
</tr>
</table>

---

## MissionFailed
+ MissionFailed is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">MissionFailed(self, missionId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
</table>

---

## MissionRewarded
+ MissionRewarded is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">MissionRewarded(self, missionId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
</table>

---

## MissionStatusInfo
+ MissionStatusInfo is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">MissionStatusInfo(self, missionStatusDict)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
<tr>
<td>missionStatusDict</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
</table>

---

## ObjectiveActivated
+ ObjectiveActivated is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">ObjectiveActivated(self, missionId, objectiveId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
<tr>
<td>objectiveId</td>
<td>int</td>
<td>Objective Id.</td>
</tr>
</table>

---

## ObjectiveCompleted
+ ObjectiveCompleted is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">ObjectiveCompleted(self, missionId, objectiveId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
<tr>
<td>objectiveId</td>
<td>int</td>
<td>Objective Id.</td>
</tr>
</table>

---

## ObjectiveFailed
+ ObjectiveFailed is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">ObjectiveFailed(self, missionId, objectiveId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
<tr>
<td>objectiveId</td>
<td>int</td>
<td>Objective Id.</td>
</tr>
</table>

---

## ObjectiveRevealed
+ ObjectiveRevealed is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">ObjectiveRevealed(self, missionId, objectiveId, missionInfo)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
<tr>
<td>objectiveId</td>
<td>int</td>
<td>Objective Id.</td>
</tr>
<tr>
<td>missionInfo</td>
<td>structure</td>
<td><a href="#missioninfo">MissionInfo</a></td>
</tr>
</table>

---

## UpdateObjectiveCounter
+ UpdateObjectiveCounter is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">UpdateObjectiveCounter(self, missionId, objectiveId, counterId, counterVal, initialVal, targetVal)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
<tr>
<td>objectiveId</td>
<td>int</td>
<td>Objective Id.</td>
</tr>
<tr>
<td>counterid</td>
<td>int</td>
<td>ToDo</td>
</tr>
<td>counterVal</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>initialVal</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>targetVal</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## UpdateObjectiveItemCounter
+ UpdateObjectiveItemCounter is [MissionLog Packet](#missionlog-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">UpdateObjectiveItemCounter(self, missionId, objectiveId, itemClassId, counterVal, targetVal)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>missionId</td>
<td>int</td>
<td>Mission Id.</td>
</tr>
<tr>
<td>objectiveId</td>
<td>int</td>
<td>Objective Id.</td>
</tr>
<tr>
<td>itemClassId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>counterVal</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>targetVal</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

***

# Party Packets
[<< Back to Packet groups by origin](#Packet-groups-by-origin)
+ These packets are used in AuctionHouse 
+ total 28 packet's
<table>
<tr>
<th>Party Packets</th>
</tr>
<tr><td><a href="#addpartymember">AddPartyMember</a></td></tr>
<tr><td><a href="#addsquadmember">AddSquadMember</a></td></tr>
<tr><td><a href="#changepartylootmethod">ChangePartyLootMethod</a></td></tr>
<tr><td><a href="#changepartylootthreshold">ChangePartyLootThreshold</a></td></tr>
<tr><td><a href="#displaypartymessage">DisplayPartyMessage</a></td></tr>
<tr><td><a href="#invitedplayertoparty">InvitedPlayerToParty</a></td></tr>
<tr><td><a href="#invitesquadconfirmationrequest">InviteSquadConfirmationRequest</a></td></tr>
<tr><td><a href="#invitetoparty">InviteToParty</a></td></tr>
<tr><td><a href="#joinsquadrequestreceived">JoinSquadRequestReceived</a></td></tr>
<tr><td><a href="#joinsquadrequestsent">JoinSquadRequestSent</a></td></tr>
<tr><td><a href="#partydisbanded">PartyDisbanded</a></td></tr>
<tr><td><a href="#partymemberlist">PartyMemberList</a></td></tr>
<tr><td><a href="#partymemberloot">PartyMemberLoot</a></td></tr>
<tr><td><a href="#partymemberroll">PartyMemberRoll</a></td></tr>
<tr><td><a href="#partymembervoiceid">PartyMemberVoiceId</a></td></tr>
<tr><td><a href="#partymembervoiceids">PartyMemberVoiceIds</a></td></tr>
<tr><td><a href="#removepartymember">RemovePartyMember</a></td></tr>
<tr><td><a href="#removesquadmember">RemoveSquadMember</a></td></tr>
<tr><td><a href="#requesttojoinleaderconfirmationrequest">RequestToJoinLeaderConfirmationRequest</a></td></tr>
<tr><td><a href="#setcurrentpartyid">SetCurrentPartyId</a></td></tr>
<tr><td><a href="#setpartyleader">SetPartyLeader</a></td></tr>
<tr><td><a href="#squadmemberlist">SquadMemberList</a></td></tr>
<tr><td><a href="#squadrequestcanceled">SquadRequestCanceled</a></td></tr>
<tr><td><a href="#squadrequestdeclined">SquadRequestDeclined</a></td></tr>
<tr><td><a href="#squadrequestsuccess">SquadRequestSuccess</a></td></tr>
<tr><td><a href="#updatepartymemberinfo">UpdatePartyMemberInfo</a></td></tr>
<tr><td><a href="#voicechatavailable">VoiceChatAvailable</a></td></tr>
<tr><td><a href="#voicechatconnectinfo">VoiceChatConnectInfo</a></td></tr>
</table>

## AddPartyMember
+ AddPartyMember is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">AddPartyMember(userId, name, classId, level, isAfk)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>ToDo</td>
</tr>
<tr>
<td>classId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>level</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>isAfk</td>
<td>bool</td>
<td>ToDo</td>
</tr>
</table>

---

## AddSquadMember
+ AddSquadMember is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">AddSquadMember(userId, entityId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>entityId</td>
<td>ulong</td>
<td>ToDo</td>
</tr>
</table>

---

## ChangePartyLootMethod
+ ChangePartyLootMethod is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">ChangePartyLootMethod(newOption)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>newOption</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## ChangePartyLootThreshold
+ ChangePartyLootThreshold is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">ChangePartyLootThreshold(newOption)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>newOption</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## DisplayPartyMessage
+ DisplayPartyMessage is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">DisplayPartyMessage(msgId, args = { })</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>msgId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>args</td>
<td>dictionary< string, string></td>
<td>ToDo</td>
</tr>
</table>

---

## InvitedPlayerToParty
+ InvitedPlayerToParty is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">InvitedPlayerToParty(inviteeName, isTargetAfk)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>inviteeName</td>
<td>string</td>
<td>ToDo</td>
</tr>
<tr>
<td>isTargetAfk</td>
<td>bool</td>
<td>ToDo</td>
</tr>
</table>

---

## InviteSquadConfirmationRequest
+ InviteSquadConfirmationRequest is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">InviteSquadConfirmationRequest(inviteeName)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>inviteeName</td>
<td>string</td>
<td>ToDo</td>
</tr>
</table>

---

## InviteToParty
+ InviteToParty is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">InviteToParty(senderName, senderSquadInfo)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>senderName</td>
<td>string</td>
<td>ToDo</td>
</tr>
<tr>
<td>senderSquadInfo</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
</table>

---

## JoinSquadRequestReceived
+ JoinSquadRequestReceived is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">JoinSquadRequestReceived(senderName, senderSquadInfo, senderUserId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>senderName</td>
<td>string</td>
<td>ToDo</td>
</tr>
<tr>
<td>senderSquadInfo</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>senderUserId</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## JoinSquadRequestSent
+ JoinSquadRequestSent is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">JoinSquadRequestSent(inviteeName, isTargetAfk)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>inviteeName</td>
<td>string</td>
<td>ToDo</td>
</tr>
<tr>
<td>isTargetAfk</td>
<td>bool</td>
<td>ToDo</td>
</tr>
</table>

---

## PartyDisbanded
+ PartyDisbanded is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr><th colspan="3">PartyDisbanded()</th></tr>
<tr><th colspan="3">0 arguments</th></tr>
</table>

---

## PartyMemberList
+ PartyMemberList is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">PartyMemberList(partyList)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>partyList</td>
<td>list< <a href="#partymember">PartyMember</a>></td>
<td>ToDo</td>
</tr>
</table>

###### PartyMember
<table>
<tr>
<th colspan="3">PartyMember(userId, name, classId, level, isAfk)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>ToDo</td>
</tr>
<tr>
<td>classId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>level</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>isAfk</td>
<td>bool</td>
<td>ToDo</td>
</tr>
</table>

---

## PartyMemberLoot
+ PartyMemberLoot is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">PartyMemberLoot(userId, creatureEntityId, lootClassIds, moneyAmount)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>creatureEntityId</td>
<td>ulong</td>
<td>ToDo</td>
</tr>
<tr>
<td>lootClassIds</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>moneyAmount</td>
<td>int</td>
<td>ToDo</td>
</tr>o</td>
</tr>
</table>

---

## PartyMemberRoll
+ PartyMemberRoll is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">PartyMemberRoll(itemClassId, winnerUserId, rolls, isGreedRoll)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>itemClassId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>winnerUserId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>rolls</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
<tr>
<td>isGreedRoll</td>
<td>bool</td>
<td>ToDo</td>
</tr>o</td>
</tr>
</table>

---

## PartyMemberVoiceId
+ PartyMemberVoiceId is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">PartyMemberVoiceId(userId, voiceId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>voiceId</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## PartyMemberVoiceIds
+ PartyMemberVoiceIds is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">PartyMemberVoiceIds(PartyMemberVoiceIds)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>memberList</td>
<td>list< <a href="#voicemember">VoiceMember</a>></td>
<td>ToDo</td>
</tr>
</table>

###### VoiceMember
<table>
<tr>
<th colspan="3">VoiceMember(userId, voiceId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>voiceId</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## RemovePartyMember
+ RemovePartyMember is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">RemovePartyMember(userId, wasKicked = False)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>wasKicked</td>
<td>bool</td>
<td>ToDo</td>
</tr>
</table>

---

## RemoveSquadMember
+ RemoveSquadMember is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">RemoveSquadMember(userId, entityId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>entityId</td>
<td>ulong</td>
<td>ToDo</td>
</tr>
</table>

---

## RequestToJoinLeaderConfirmationRequest
+ RequestToJoinLeaderConfirmationRequest is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">RequestToJoinLeaderConfirmationRequest(inviteeName)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>inviteeName</td>
<td>string</td>
<td>ToDo</td>
</tr>
</table>

---

## SetCurrentPartyId
+ SetCurrentPartyId is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">SetCurrentPartyId(squadId, wasKicked = False)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>squadId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>wasKicked</td>
<td>bool</td>
<td>ToDo</td>
</tr>
</table>

---

## SetPartyLeader
+ SetPartyLeader is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">SetPartyLeader(userId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

---

## SquadMemberList
+ SquadMemberList is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">SquadMemberList(squadMembers, partyExclusiveMap)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>squadMembers</td>
<td>list< <a href="#squadmember">SquadMember</a>></td>
<td>ToDo</td>
</tr>
<tr>
<td>partyExclusiveMap</td>
<td>int</td>
<td>ToDo</td>
</tr>
</table>

###### SquadMember
<table>
<tr>
<th colspan="3">SquadMember(userId, entityId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>entityId</td>
<td>ulong</td>
<td>ToDo</td>
</tr>
</table>

---

## SquadRequestCanceled
+ SquadRequestCanceled is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">SquadRequestCanceled(inviterName)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>inviterName</td>
<td>string</td>
<td>ToDo</td>
</tr>
</table>

---

## SquadRequestDeclined
+ SquadRequestDeclined is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">SquadRequestDeclined(receiverName)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>receiverName</td>
<td>string</td>
<td>ToDo</td>
</tr>
</table>

---

## SquadRequestSuccess
+ SquadRequestSuccess is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">SquadRequestSuccess(inviteeName)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>inviteeName</td>
<td>string</td>
<td>ToDo</td>
</tr>
</table>

---

## UpdatePartyMemberInfo
+ UpdatePartyMemberInfo is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">UpdatePartyMemberInfo(userId, name, classId, level, isAfk)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>ToDo</td>
</tr>
<tr>
<td>classId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>level</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>isAfk</td>
<td>bool</td>
<td>ToDo</td>
</tr>
</table>

---

## VoiceChatAvailable
+ VoiceChatAvailable is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">VoiceChatAvailable(isAvail)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>isAvail</td>
<td>bool</td>
<td>ToDo</td>
</tr>
</table>

---

## VoiceChatConnectInfo
+ VoiceChatConnectInfo is [Party Packet](#party-packets)
+ info ToDo
<table>
<tr>
<th colspan="3">VoiceChatConnectInfo(serverAddr, groupId, playerId, token)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>serverAddr</td>
<td>string</td>
<td>ToDo</td>
</tr>
<tr>
<td>groupId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>playerId</td>
<td>int</td>
<td>ToDo</td>
</tr>
<tr>
<td>token</td>
<td>unknown</td>
<td>ToDo</td>
</tr>
</table>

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
