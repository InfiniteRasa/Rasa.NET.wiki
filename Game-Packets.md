Game packets are sent and received inside Protocol Packets, namely:
* CallMethodMessage: Server to client comunication
* CallServerMethodMessage: Client to server communication

The packets contain a marshalled python object: a tuple with the actual data inside that.
# Packet Groups
<table>
<tr><th>Packet groups</th></tr>
<tr><td><a href="#character-selection">Character Selection</a></td></tr>
<tr><td><a href="#entering-the-world">Entering the world</a></td></tr>
<tr><td><a href="#client-packets">Client Packets</a></td></tr>
<tr><td><a href="#communicator-packets">Communicator Packets</a></td></tr>
</table>

***

# Character selection
The character selection if the first step in logging in to the game, after the client authenticated itself.

<table>
<tr>
<th>Packets</th>
</tr>
<tr><td><a href="#begincharacterselection">BeginCharacterSelection</a></td></tr>
<tr><td><a href="#charactercreatesuccess">CharacterCreateSuccess</a></td></tr>
</table>

---

## BeginCharacterSelection
BeginCharacterSelection is <a href="#client-packets">Client Packet</a>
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
<td>familyName</td>
<td>string</td>
<td>The family name that is associated with the account.</td>
</tr>
<tr>
<td>hasCharacters</td>
<td>bool</td>
<td>True, if there are characters already for this account.</td>
</tr>
<tr>
<td>userId</td>
<td>int</td>
<td>The account id of the user.</td>
</tr>
<tr>
<td>enabledRaces</td>
<td>tuple of ints</td>
<td>The ids of the races that are enabled, so characters can be created with those races.</td>
</tr>
<tr>
<td>canSkipBootcamp </td>
<td>bool</td>
<td>The bootcamp can be skipped.</td>
</tr>
</table>

---

## CharacterCreateSuccess
CharacterCreateSuccess is <a href="#client-packets">Client Packet</a>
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

***

# Entering the world
These packets are responsible to enter the selected character into the world.

***

# Client Packets
<a href="#packet-groups"><< Back to Packet Groups</a>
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

## BeginTeleport
BeginTeleport is <a href="#client-packets">Client Packet</a>
+ Inform client that character teleportation sequence is started
<table>
<tr>
<th>BeginTeleport()</th>
</tr>
<tr>
<th>BeginTeleport have 0 arguments</th>
</tr>
</table>

---

## CharacterDeleteSuccess
CharacterDeleteSuccess is <a href="#client-packets">Client Packet</a>
+ Inform client does account still have character's or not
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
+ Inform client about character saved options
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
<td>list<a href="#options">(options)</a></td>
<td>List of options.</td>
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
+ Inform client about available instances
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
<td>list of int's</td>
<td>List of instances id's.</td>
</tr>
</table>

---

## CreatePhysicalEntity
CreatePhysicalEntity is <a href="#client-packets">Client Packet</a>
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
<td>list<a href="#entitydata">(EntityData)</a></td>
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
DeleteCharacterFailed is <a href="#client-packets">Client Packet</a>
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
GeneratedCharacterName is <a href="#client-packets">Client Packet</a>
+ GeneratedCharacterName(name)

---
## GeneratedFamilyName
GeneratedFamilyName is <a href="#client-packets">Client Packet</a>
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
PreWonkavate is <a href="#client-packets">Client Packet</a>
+ PreWonkavate(wonkType)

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
UserCreationFailed is <a href="#client-packets">Client Packet</a>
+ UserCreationFailed(errorCode)

---
## UserOptions
UserOptions is <a href="#client-packets">Client Packet</a>
+ UserOptions(optionsList)

***

# Communicator packets
<a href="#packet-groups"><< Back to Packet Groups</a>
+ The communicator is that part of the client in charge of the chat messages.
<table>
<tr>
<th>Packets</th>
</tr>
<tr><td><a href="#addfriendack"><AddFriendAck</a></td></tr>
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
<tr><td><a href="#removeignoreack">RemoveIgnoreAck</a></td></tr>
<tr><td><a href="#removefriendack">RemoveFriendAck</a></td></tr>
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
+ Informs the client is new friend added successfuly or not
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
+ info => ToDo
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
+ info => ToDo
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
<td>list of int's</td>
<td><a href="#channelinfo">ChannelInfo</a></td>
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
<th>ChannelInfo[0] = ChannelId</th>
<tr/>
<tr>
<th>ChannelInfo[1] = MapEntityId</th>
<tr/>
<tr>
<th>ChannelInfo[2] = MapContextId</th>
<tr/>
</table>

---

## ChatChannelJoined
ChatChannelJoined is <a href="#communicator-packets">Communicator Packet</a>
+ info => ToDo

+ note: Cliend doesn't use mapEntityId, so send NoneStruct insted.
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
<td>Player name.</td>
</tr>
<tr>
<td>mapEntityId</td>
<td>int</td>
<td></td>
</tr>
<tr>
<td>gameContextId</td>
<td>int</td>
<td>Id of message filter.</td>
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
