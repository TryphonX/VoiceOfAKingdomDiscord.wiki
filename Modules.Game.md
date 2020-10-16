#### Table of Contents
* [**Constructors**](#constructors)
	* [Game(CommandHandler, Request.Source)](#gamecommandhandler-requestsource)
* [**Properties**](#properties)
	* [PlayerID](#playerid)
	* [ChannelID](#channelid)
	* [Date](#date)
	* [MonthsInControl](#monthsincontrol)
	* [BirthDate](#birthdate)
	* [Age](#age)
	* [KingdomStats](#kingdomstats)
	* [PersonalStats](#personalstats)
	* [CurrentRequest](#currentrequest)
	* [RequestSource](#requestsource)
	* [IsDead](#isdead)
	* [IsCaptured](#iscaptured)
	* [MonthsCaptured](#monthscaptured)
* [**Methods**](#methods)
	* [Parse(XmlElement, CommandHandler)](#parsexmlelement-commandhandler)

# Constructors
## Game(CommandHandler, Request.Source)
```csharp
public Game(CommandHandler cmdHandler, Request.Source requestSource)
```
|  Parameter	|   Description     |
|:-------------:|:------------------|
| cmdHandler	| The [CommandHandler](./Modules.CommandHandler) that was used when calling the start command.|
| requestSource	| The [Request.Source](./Modules.Request#source) to be used in the game.|

<br><br><br>

# Properties
## PlayerID
Returns the player's discord user id.
```csharp
public ulong PlayerID { get; }
```
Type: System.Int64

___
## ChannelID
Returns the ID of the channel created for the game.
```csharp
public ulong ChannelID { get; private set; }
```
Type: System.Int64

___
## Date
The in-game date.
```csharp
public DateTime Date { get; set; }
```
Type: System.DateTime

___
## MonthsInControl
The amount of months that has passed since the start of the game.
```csharp
public int MonthsInControl { get; set; }
```
Type: System.Int32

___
## BirthDate
The player's in-game birthdate. Used to calculate age.
```csharp
public DateTime BirthDate { get; }
```
Type: System.DateTime

___
## Age
The player's age.
```csharp
public short Age { get; set; }
```
Type: System.Int16

___
## KingdomStats
The stats of the kingdom.
```csharp
public KingdomStats KingdomStats { get; set; }
```
Type: [Modules.KingdomStats](./Modules.KingdomStats)

___
## PersonalStats
The player's personal stats.
```csharp
public PersonalStats PersonalStats { get; set; }
```
Type: [Modules.PersonalStats](./Modules.PersonalStats)

___
## CurrentRequest
The active request of the game.
```csharp
public Request CurrentRequest { get; set; }
```
Type: [Request](./Modules.Request)

___
## RequestSource
The source of the game's requests.
```csharp
public Request.Source RequestSource { get; }
```
Type: [Request.Source](./Modules.Request#source)

___
## IsDead
Whether the player is dead or not. Useful for identifying finished (but, not yet closed games).
```csharp
public bool IsDead { get; set; }
```
Type: System.Boolean

___
## IsCaptured
Whether the player is captured or not.
```csharp
public bool IsCaptured { get; set; }
```
Type: System.Boolean

___
## MonthsCaptured
The amount of months that has passed since being imprisoned.
```csharp
public int MonthsCaptured { get; set; }
```
Type: System.Int32

# Methods
## Parse(XmlElement, CommandHandler)
Parses an XmlElement into a Game, then sends a message to inform the user the game loaded.
```csharp
public static Parse(XmlElement element, CommandHandler cmdHandler)
```
Type: [Modules.Game](./Modules.Game)

|  Parameter    |   Description     													|
|:-------------:|:-----------------														|
| element		| The xml element that has all the values needed to create a new game.	|
| cmdHandler 	| The [CommandHandler](./Modules.CommandHandler) used to call the load command. |