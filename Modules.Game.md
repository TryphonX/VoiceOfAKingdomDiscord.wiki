#### Table of Contents
* [**Constructors**](#constructors)
	* [Game(ulong, CommandHandler)](#gameulong-commandhandler)
* [**Properties**](#properties)
	* [PlayerID](#playerid)
	* [ChannelID](#channelid)
	* [Date](#date)
	* [MonthsInControl](#monthsincontrol)
	* [KingdomStats](#kingdomstats)
	* [PersonalStats](#personalstats)
	* [CurrentRequest](#currentrequest)
	* [isDead](#isdead)

# Constructors
## Game(ulong, CommandHandler)
```csharp
public Game(ulong userID, CommandHandler cmdHandler)
```
|  Parameter	|   Description     |
|:-------------:|:------------------|
| userID		| The id of the player starting the game. |
| cmdHandler	| The [CommandHandler](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.CommandHandler) that was used when calling the start command.|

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
The amount of months that has passed since the start of the game.<br>
>Note: This property will always show 1 month more than the months that actually _passed_. When you are in your first month in control, 0 months have passed, but the value of this property will be 1.
```csharp
public int MonthsInControl { get; set; }
```
Type: System.Int32

___
## KingdomStats
The stats of the kingdom.
```csharp
public KingdomStatsClass KingdomStats { get; set; }
```
Type: [Game.KingdomStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Game.KingdomStatsClass)

___
## PersonalStats
The player's personal stats.
```csharp
public PersonalStatsClass PersonalStats { get; set; }
```
Type: [Game.PersonalStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Game.PersonalStatsClass)

___
## CurrentRequest
The active request of the game.
```csharp
public Request CurrentRequest { get; set; }
```
Type: [Request](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Request)

___
## IsDead
Whether the player is dead or not. Useful for identifying finished (but, not yet closed games).
```csharp
public bool IsDead { get; set; }
```
Type: System.Boolean