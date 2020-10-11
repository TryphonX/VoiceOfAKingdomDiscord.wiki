The class that manages all the games and their actions.

#### Table of Contents
* [**Constructors**](#constructors)
	* [GameManager()](#gamemanager)
* [**Properties**](#properties)
	* [Games](#games)
	* [Requests](#requests)
* [**Methods**](#methods)
	* [HasGame(ulong)](#hasgameulong)
	* [TryGetGame(ulong, out Game)](#trygetgameulong-outgame)
	* [SendEndGameMsg(Game)](#sendendgamemsggame)
	* [EndGame(Game)](#endgamegame)
	* [GetNewMonthEmbed(Game, Game.KingdomStatsClass, Game.PersonalStatsClass)](#getnewmonthembedgame-gamekingdomstatsclass-gamepersonalstatsclass)
	* [ResolveRequest(Game, bool)](#resolverequestgame-bool)
	* [GetRandomRequest()](#getrandomrequest)

# Constructors
## GameManager()
```csharp
public GameManager()
```

<br><br><br>

# Properties
## Games
The list of all the running games.
```csharp
public List<Game> Games { get; }
```
Type: System.Collection.Generic.List<[Modules.Game](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Game)>

___
## Requests
The list of all possible requests.
```csharp
public List<Request> Requests { get; }
```
Type: System.Collection.Generic.List<[Modules.Request](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Request)>

<br><br><br>

# Methods
## HasGame(ulong)
Searches through the games for a game with this user as the player.
```csharp
public static bool HasGame(ulong userID)
```
Type: System.Boolean
|  Parameter    |   Description     								|
|:-------------:|:-----------------									|
| userID		| The id of the user whose game you're looking for. |

___
## TryGetGame(ulong, out Game)
Searches through the games for a game with this user as the player. Returns if it was successful or not.
```csharp
public static bool TryGetGame(ulong userID, out Game game)
```
Type: bool
|  Parameter    |   Description     								|
|:-------------:|:------------------								|
| userID 		| The id of the user whose game you're looking for. |
| game			| The user's [Game](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Game), if successful. Otherwise, `null`.|

___
## SendEndGameMsg(Game)
Sends an Embed informing the user the game has ended to the game's channel.
```csharp
public static void SendEndGameMsg(Game game)
```
Type: void
|  Parameter    |   Description     						|
|:-------------:|:------------------						|
| game			| The [Game](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Game) you're sending the mesage for.	|

___
## EndGame(Game)
Closes the game specified. Return true if successful.
```csharp
public static bool EndGame(Game game)
```
Type: System.Boolean
|  Parameter    |   Description     								|
|:-------------:|:------------------								|
| game			| The [Game](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Game) you want to end.	|

___
## GetNewMonthEmbed(Game, Game.KingdomStatsClass, Game.PersonalStatsClass)
Returns the next month's embed ready to be sent.
```csharp
public static Embed GetNewMonthEmbed(Game game,
            Game.KingdomStatsClass kingdomStatsChanges = null,
            Game.PersonalStatsClass personalStatsChanges = null)
```
Type: Discord.Embed
|  Parameter    		|   Description     								|
|:-------------:		|:------------------								|
| game					| The [Game](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Game) you want the embed for.	|
| kingdomStatsChanges	| The [Game.KingdomStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Game.KingdomStatsClass) of the previous [Request](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Request). |
| personalStatsChanges	| The [Game.PersonalStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Game.PersonalStatsClass) of the previous [Request](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Request). |

___
## ResolveRequest(Game, bool)
Resolves the Request and then either ends the game or proceeds to the next request.
```csharp
public static void ResolveRequest(Game game, bool accepted)
```
Type: void
|  Parameter    |   Description     										|
|:-------------:|:------------------										|
| game			| The [Game](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Game) that needs its request resolved.	|
| accepted		| Whether the player accepted their last request or not.	|

___
## GetRandomRequest()
Returns a random request from the [Requests](#requests) property
```csharp
public static Request GetRandomRequest()
```
Type: [Modules.Request](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Request)