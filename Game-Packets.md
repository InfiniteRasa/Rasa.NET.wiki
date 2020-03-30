Game packets are sent and received inside Protocol Packets, namely:
* CallMethodMessage: Server to client comunication
* CallServerMethodMessage: Client to server communication

The packets contain a marshalled python object: a tuple with the actual data inside that.

<table>
<tr><th>Packet groups</th></tr>
<tr><td><a href="#character-selection">Character Selection</a></td></tr>
<tr><td><a href="#entering-the-world">Entering the world</a></td></tr>
<tr><td><a href="#client-packets">Client Packets</a></td></tr>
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
These packets are client methods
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
<td>Time in ms, how long it takes the client to respond.</td>
</tr>
</table>

---

## BeginTeleport
+ Packet that start teleportation sequence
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
+ Return does account still have characters or not.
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
+ Keeps track of saved character options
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
+ Display an instance list the user can choose from to go to a shared map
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
<td>list<a href="#instances">(instances)</a></td>
<td>List of instances.</td>
</tr>
</table>

###### Instances
<table>
<tr>
<th colspan="3">Instance(instanceId)</th>
</tr>
<tr>
<th>Field name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>instanceId</td>
<td>int</td>
<td>Id of instance.</td>
</tr>
</table>

---

## CreatePhysicalEntity
+ Informs the client to create a physical entity using the given information.
The entityId and classId parameters are required for the client entity
manager's CreateEntity method.  The entityData parameter is a list of tuples
of the form (methodName, methodArgs).  The methodName is transformed into
Recv_ + methodName before calling it on the entity.

CreatePhysicalEntity(entityId, classId, entityData)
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
<td>list</td>
<td>List of entity data.These packets will be called on the newly created entity. It behaves the same as if we've sent them separately. Order matters</td>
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
CustomizationChoices(entityId, choices)

---
## DeleteCharacterFailed
DeleteCharacterFailed()

---
## DestroyPhysicalEntity
DestroyPhysicalEntity(entityId)

---
## DevRQSWindow
DevRQSWindow()

---
## DevStartMapAck
DevStartMapAck(contextIdList)

---
## DisplayDestinationContextNotification
DisplayDestinationContextNotification(contextID)

---
## DisplayMapErrors
DisplayMapErrors(errorList)

---

## DisplayPlayerNotification
DisplayPlayerNotification(notificationTypeId, msgId, args = { })

---
## DisplayPlayerTutorialNotification
DisplayPlayerTutorialNotification(tutorialId)

---
## DisplaySystemMessage
DisplaySystemMessage(msgId, args = { }, filterId = _clientmessagefilter.SYSTEM_GENERAL)

---
## EnableDevCommands
EnableDevCommands()

---
## EnteredWaypoint
EnteredWaypoint(currentMapId, gameContextId, mapWaypointInfoList, tempWormholes, waypointTypeId, currentWaypointId = None)

---
## ExitedWaypoint
ExitedWaypoint()

---
## FatalError
FatalError(msgId, args = { })

---
## GeneratedCharacterName
GeneratedCharacterName(name)

---
## GeneratedFamilyName
GeneratedFamilyName(name)

---
## GmGotoMapAck
GmGotoMapAck(mapList)

---
## GmGotoStartGroupAck
GmGotoStartGroupAck(startGroups)

---
## GmKillMapAck
GmKillMapAck(mapList)

---
## GmShowUserMissionsAck
GmShowUserMissionsAck(userId, displayName, missionInfo)

---
## GotLoot
GotLoot(creatureEntityId, entityClassIdList, moneyAmount, creditType = _credittype.FUND)

---
## InventoryDisabled
InventoryDisabled(bDisabled)

---
## LogoutTimeRemaining
LogoutTimeRemaining(timeRemaining)

---
## NonFatalError
NonFatalError(msgId, args = { })

---
## Notification
Notification(notificationId, notificationArgs)

---
## PlayTutorialAudio
PlayTutorialAudio(audioSetId)

---
## PreWonkavate
PreWonkavate(wonkType)

---
## QAGiveMissionAck
QAGiveMissionAck(missionList)

---
## RequestMovementBlock
RequestMovementBlock()

---
## ReviveRequestInfo
ReviveRequestInfo(reviveInfoTuple)

---
## RunCameraScript
RunCameraScript(scriptId)

---
## SalaryPaid
SalaryPaid(salaryAmount)

---
## ServerCollisionData
ServerCollisionData(collisionData)

---
## ServerPerformanceMetrics
ServerPerformanceMetrics(avgLoopsPerSecond, peakLoopMs)

---
## SetControlledActorId
SetControlledActorId(actorId)

---
## SetCurrentContextId
SetCurrentContextId(contextId)

---
## SetIsContextOwner
SetIsContextOwner(isOwner)

---
## SetIsGM
SetIsGM(isGM)

---
## SetKillStreak
SetKillStreak(count)

---
## StartTrackingScriptableClientEvent
StartTrackingScriptableClientEvent(eventId)

---
## StopTrackingScriptableClientEvent
StopTrackingScriptableClientEvent(eventId)

---
## UnrequestMovementBlock
UnrequestMovementBlock()

---
## UpdatePhysicalEntity
UpdatePhysicalEntity(entityId, entityData)

---
## UserCreationFailed
UserCreationFailed(errorCode)

---
## UserOptions
UserOptions(optionsList)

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
