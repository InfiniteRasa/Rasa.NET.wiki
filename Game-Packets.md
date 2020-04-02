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
</table>

***

# Character selection
<a href="#Packet-groups-by-usage"><< Back to Packet groups by usage</a>
+ The character selection if the first step in logging in to the game, after the client authenticated itself.
<table>
<tr>
<th>Packets</th>
</tr>
<tr><td><a href="#begincharacterselection">BeginCharacterSelection</a></td></tr>
<tr><td><a href="#charactercreatesuccess">CharacterCreateSuccess</a></td></tr>
<tr><td><a href="#characterdeletesuccess">CharacterDeleteSuccess</a></td></tr>
<tr><td><a href="#characterinfo"><span style="color:red">CharacterInfo</span></a></td></tr>
<tr><td><a href="#createphysicalentity">CreatePhysicalEntity</a></td></tr>
<tr><td><a href="#deletecharacterfailed">DeleteCharacterFailed</a></td></tr>
<tr><td><a href="#generatedcharactername">GeneratedCharacterName</a></td></tr>
<tr><td><a href="#generatedfamilyname">GeneratedFamilyName</a></td></tr>
<tr><td><a href="#usercreationfailedpacket">UserCreationFailedPacket</a></td></tr>
</table>

***

# Entering the world
<a href="#Packet-groups-by-usage"><< Back to Packet groups by usage</a>
+ These packets are responsible to enter the selected character into the world.
<table>
<tr>
<th>Packets</th>
</tr>
<tr><td><a href="#prewonkavate">PreWonkavate</a></td></tr>
<tr><td><a href="#setisgm">SetIsGM</a></td></tr>
<tr><td><a href="#wonkavate"><span style="color:red">Wonkavate</span></a></td></tr>
</table>

***

# AuctionHouse Packets
<a href="#Packet-groups-by-origin"><< Back to Packet groups by origin</a>
+ These packets are used in AuctionHouse 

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
AuctionBuyoutFailed is <a href="#auctionhouse-packets">AuctionHouse Packet</a>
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
AuctionBuyoutFailed is <a href="#auctionhouse-packets">AuctionHouse Packet</a>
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
AuctionBuyoutFailed is <a href="#auctionhouse-packets">AuctionHouse Packet</a>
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
AuctionBuyoutFailed is <a href="#auctionhouse-packets">AuctionHouse Packet</a>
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
AuctionExpired is <a href="#auctionhouse-packets">AuctionHouse Packet</a>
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
AuctionSold is <a href="#auctionhouse-packets">AuctionHouse Packet</a>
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
AuctionStatusFailed is <a href="#auctionhouse-packets">AuctionHouse Packet</a>
+ Inform the client that auctioned item was sold.

+ <span style="color:red"><b>note: This methos is emtpy on client side, so we dont need to use it.</b></span>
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
AuctionStatusSuccess is <a href="#auctionhouse-packets">AuctionHouse Packet</a>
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
<td><span style="color:red"><b>ToDo</b></span></td>
<td>Unknown.</td>
</tr>
</table>

---

## CancelAuctionFailed
CancelAuctionFailed is <a href="#auctionhouse-packets">AuctionHouse Packet</a>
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
CancelAuctionSuccess is <a href="#auctionhouse-packets">AuctionHouse Packet</a>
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
QueryFailed is <a href="#auctionhouse-packets">AuctionHouse Packet</a>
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
QuerySuccess is <a href="#auctionhouse-packets">AuctionHouse Packet</a>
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
<td><span style="color:red"><b>ToDo</b></span></td>
<td>Unknown.</td>
</tr>
</table>

***

# Clan Packets
<a href="#Packet-groups-by-origin"><< Back to Packet groups by origin</a>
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
ClanCreated is <a href="#clan-packets">Clan Packet</a>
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
ClanDeleted is <a href="#clan-packets">Clan Packet</a>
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
ClanDisbanded is <a href="#clan-packets">Clan Packet</a>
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
ClanMembersRosterBegin is <a href="#clan-packets">Clan Packet</a>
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
ClanMembersRosterEnd is <a href="#clan-packets">Clan Packet</a>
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
DisplayClanLeaderInfo is <a href="#clan-packets">Clan Packet</a>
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
<td>sData</td>
<td>structure</td>
<td><a href="#clanmemberdata">ClanMemberData</a></td>
</tr>
</table>

---

## DisplayClanMemberInfo
DisplayClanMemberInfo is <a href="#clan-packets">Clan Packet</a>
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
<td>sData</td>
<td>structure</td>
<td><a href="#clanmemberdata">ClanMemberData</a></td>
</tr>
</table>

---

## DisplayClanMemberInfoHeader
DisplayClanMemberInfoHeader is <a href="#clan-packets">Clan Packet</a>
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
DisplayClanMessage is <a href="#clan-packets">Clan Packet</a>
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
<td>dictonary< string, string></td>
<td>Dictionary of string key value pair</td>
</tr>
</table>

---

## GetPvPClanStatus
GetPvPClanStatus is <a href="#clan-packets">Clan Packet</a>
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
InviteToClan is <a href="#clan-packets">Clan Packet</a>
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
PlayerJoinedClan is <a href="#clan-packets">Clan Packet</a>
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
PlayerLeftClan is <a href="#clan-packets">Clan Packet</a>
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
SetClanData is <a href="#clan-packets">Clan Packet</a>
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
<td>sData</td>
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
SetClanMemberData is <a href="#clan-packets">Clan Packet</a>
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
<td>sData</td>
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
<a href="#Packet-groups-by-origin"><< Back to Packet groups by origin</a>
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
AckPing is <a href="#client-packets">Client Packet</a>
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
BeginCharacterSelection is <a href="#client-packets">Client Packet</a> and used in <a href="#character-selection">Character Selection</a>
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
<td><a href="https://github.com/InfiniteRasa/Rasa.NET/wiki/Game-DB-Tables#account">canSkipBootcamp</a></td>
<td>bool</td>
<td>The bootcamp can be skipped.</td>
</tr>
</table>

---

## BeginTeleport
BeginTeleport is <a href="#client-packets">Client Packet</a>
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
CharacterCreateSuccess is <a href="#client-packets">Client Packet</a> and used in <a href="#character-selection">Character Selection</a>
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
CharacterDeleteSuccess is <a href="#client-packets">Client Packet</a> and used in <a href="#character-selection">Character Selection</a>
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
CharacterOptions is <a href="#client-packets">Client Packet</a>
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
ChooseInstanceList is <a href="#client-packets">Client Packet</a>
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
CreatePhysicalEntity is <a href="#client-packets">Client Packet</a> and used in <a href="#character-selection">Character Selection</a>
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
<td>int</td>
<td>Unique Id generated by server.</td>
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
CustomizationChoices is <a href="#client-packets">Client Packet</a>
+ CustomizationChoices(entityId, choices)

---
## DeleteCharacterFailed
DeleteCharacterFailed is <a href="#client-packets">Client Packet</a> and used in <a href="#character-selection">Character Selection</a>
+ DeleteCharacterFailed()

---
## DestroyPhysicalEntity
DestroyPhysicalEntity is <a href="#client-packets">Client Packet</a>
+ DestroyPhysicalEntity(entityId)

---
## DevRQSWindow
DevRQSWindow is <a href="#client-packets">Client Packet</a>
+ DevRQSWindow()

---
## DevStartMapAck
DevStartMapAck is <a href="#client-packets">Client Packet</a>
+ DevStartMapAck(contextIdList)

---
## DisplayDestinationContextNotification
DisplayDestinationContextNotification is <a href="#client-packets">Client Packet</a>
+ DisplayDestinationContextNotification(contextID)

---
## DisplayMapErrors
DisplayMapErrors is <a href="#client-packets">Client Packet</a>
+ DisplayMapErrors(errorList)

---

## DisplayPlayerNotification
DisplayPlayerNotification is <a href="#client-packets">Client Packet</a>
+ DisplayPlayerNotification(notificationTypeId, msgId, args = { })

---
## DisplayPlayerTutorialNotification
DisplayPlayerTutorialNotification is <a href="#client-packets">Client Packet</a>
+ DisplayPlayerTutorialNotification(tutorialId)

---
## DisplaySystemMessage
DisplaySystemMessage is <a href="#client-packets">Client Packet</a>
+ DisplaySystemMessage(msgId, args = { }, filterId = _clientmessagefilter.SYSTEM_GENERAL)

---
## EnableDevCommands
EnableDevCommands is <a href="#client-packets">Client Packet</a>
+ EnableDevCommands()

---
## EnteredWaypoint
EnteredWaypoint is <a href="#client-packets">Client Packet</a>
+ EnteredWaypoint(currentMapId, gameContextId, mapWaypointInfoList, tempWormholes, waypointTypeId, currentWaypointId = None)

---
## ExitedWaypoint
ExitedWaypoint is <a href="#client-packets">Client Packet</a>
+ ExitedWaypoint()

---
## FatalError
FatalError is <a href="#client-packets">Client Packet</a>
+ FatalError(msgId, args = { })

---
## GeneratedCharacterName
GeneratedCharacterName is <a href="#client-packets">Client Packet</a> and used in <a href="#character-selection">Character Selection</a>
+ GeneratedCharacterName(name)

---
## GeneratedFamilyName
GeneratedFamilyName is <a href="#client-packets">Client Packet</a> and used in <a href="#character-selection">Character Selection</a>
+ GeneratedFamilyName(name)

---
## GmGotoMapAck
GmGotoMapAck is <a href="#client-packets">Client Packet</a>
+ GmGotoMapAck(mapList)

---
## GmGotoStartGroupAck
GmGotoStartGroupAck is <a href="#client-packets">Client Packet</a>
+ GmGotoStartGroupAck(startGroups)

---
## GmKillMapAck
GmKillMapAck is <a href="#client-packets">Client Packet</a>
+ GmKillMapAck(mapList)

---
## GmShowUserMissionsAck
GmShowUserMissionsAck is <a href="#client-packets">Client Packet</a>
+ GmShowUserMissionsAck(userId, displayName, missionInfo)

---
## GotLoot
GotLoot is <a href="#client-packets">Client Packet</a>
+ GotLoot(creatureEntityId, entityClassIdList, moneyAmount, creditType = _credittype.FUND)

---
## InventoryDisabled
InventoryDisabled is <a href="#client-packets">Client Packet</a>
+ InventoryDisabled(bDisabled)

---
## LogoutTimeRemaining
LogoutTimeRemaining is <a href="#client-packets">Client Packet</a>
+ LogoutTimeRemaining(timeRemaining)

---
## NonFatalError
NonFatalError is <a href="#client-packets">Client Packet</a>
+ NonFatalError(msgId, args = { })

---
## Notification
Notification is <a href="#client-packets">Client Packet</a>
+ Notification(notificationId, notificationArgs)

---
## PlayTutorialAudio
PlayTutorialAudio is <a href="#client-packets">Client Packet</a>
+ PlayTutorialAudio(audioSetId)

---
## PreWonkavate
PreWonkavate is <a href="#client-packets">Client Packet</a> and used in <a href="#entering-the-world">Entering the world</a>
+ PreWonkavatePacket initialize loading screen

+ <span style="color:magenta">note: Client doesn't use wonkType, so we send 0 insted.</span>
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
<td><span style="color:red">Not used.</span></td>
</tr>
</table>

---

## QAGiveMissionAck
QAGiveMissionAck is <a href="#client-packets">Client Packet</a>
+ QAGiveMissionAck(missionList)

---

## RequestMovementBlock
RequestMovementBlock is <a href="#client-packets">Client Packet</a>
+ RequestMovementBlock()

---
## ReviveRequestInfo
ReviveRequestInfo is <a href="#client-packets">Client Packet</a>
+ ReviveRequestInfo(reviveInfoTuple)

---
## RunCameraScript
RunCameraScript is <a href="#client-packets">Client Packet</a>
+ RunCameraScript(scriptId)

---
## SalaryPaid
ServerCollisionData is <a href="#client-packets">Client Packet</a>
+ SalaryPaid(salaryAmount)

---
## ServerCollisionData
ServerCollisionData is <a href="#client-packets">Client Packet</a>
+ ServerCollisionData(collisionData)

---
## ServerPerformanceMetrics
ServerPerformanceMetrics is <a href="#client-packets">Client Packet</a>
+ ServerPerformanceMetrics(avgLoopsPerSecond, peakLoopMs)

---
## SetControlledActorId
SetControlledActorId is <a href="#client-packets">Client Packet</a>
+ SetControlledActorId(actorId)

---
## SetCurrentContextId
SetCurrentContextId is <a href="#client-packets">Client Packet</a>
+ SetCurrentContextId(contextId)

---
## SetIsContextOwner
SetIsContextOwner is <a href="#client-packets">Client Packet</a>
+ SetIsContextOwner(isOwner)

---
## SetIsGM
SetIsGM is <a href="#client-packets">Client Packet</a>
+ SetIsGM(isGM)

---
## SetKillStreak
SetKillStreak is <a href="#client-packets">Client Packet</a>
+ SetKillStreak(count)

---
## StartTrackingScriptableClientEvent
StartTrackingScriptableClientEvent is <a href="#client-packets">Client Packet</a>
+ StartTrackingScriptableClientEvent(eventId)

---
## StopTrackingScriptableClientEvent
StopTrackingScriptableClientEvent is <a href="#client-packets">Client Packet</a>
+ StopTrackingScriptableClientEvent(eventId)

---
## UnrequestMovementBlock
UnrequestMovementBlock is <a href="#client-packets">Client Packet</a>
+ UnrequestMovementBlock()

---
## UpdatePhysicalEntity
UpdatePhysicalEntity is <a href="#client-packets">Client Packet</a>
+ UpdatePhysicalEntity(entityId, entityData)

---
## UserCreationFailed
UserCreationFailed is <a href="#client-packets">Client Packet</a> and used in <tr><td><a href="#character-selection">Character Selection</a></td></tr>
+ UserCreationFailed(errorCode)

---
## UserOptions
UserOptions is <a href="#client-packets">Client Packet</a>
+ UserOptions(optionsList)

***

# Communicator packets
<a href="#Packet-groups-by-origin"><< Back to Packet groups by origin</a>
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
AddFriendAck is <a href="#communicator-packets">Communicator Packet</a>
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
AdminMessage is <a href="#communicator-packets">Communicator Packet</a>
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
ChannelChat is <a href="#communicator-packets">Communicator Packet</a>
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
ChatChannelJoined is <a href="#communicator-packets">Communicator Packet</a>
+ info => ToDo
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
ChatChannelLeft is <a href="#communicator-packets">Communicator Packet</a>
+ info => ToDo


+ <span style="color:magenta">note: Client doesn't use mapEntityId and gameContextId, and they are set by default to none, so we can send only 1 argument.</span>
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
<td><span style="color:red">not used</span></td>
</tr>
<tr>
<td>gameContextId</td>
<td>int</td>
<td><span style="color:red">not used</span></td>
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
