The class that manages all the games and their actions.

#### Table of Contents
* [**Properties**](#properties)
	* [Games](#games)
	* [DefaultRequests](#defaultrequests)
	* [CustomRequests](#customrequests)
	* [HasCustomRequests](#hascustomrequests)
* [**Methods**](#methods)
	* [ReloadRequests(bool)](#reloadrequestsbool)
	* [HasGame(ulong)](#hasgameulong)
	* [TryGetGame(ulong, out Game)](#trygetgameulong-outgame)
	* [SendEndGameMsg(Game)](#sendendgamemsggame)
	* [EndGame(Game)](#endgamegame)
	* [GetNewRequestEmbed(Game, KingdomStats, PersonalStats)](#getnewrequestembedgame-KingdomStats-PersonalStats)
	* [ResolveRequest(Game, bool)](#resolverequestgame-bool)
	* [GetRandomRequest(Request.Source)](#getrandomrequestrequestsource)
	* [UpdateAge(Game)](#updateagegame)
	* [Save(Game)](#savegame)
	* [Load(CommandHandler)](#loadcommandhandler)
	* [DiscardSave(ulong)](#discardsaveulong)

# Properties
## Games
The list of all the running games.
```csharp
public List<Game> Games { get; }
```
Type: System.Collection.Generic.List<[Modules.Game](./Modules.Game)>

___
## DefaultRequests
The list of all default requests.
```csharp
public List<Request> DefaultRequests { get; }
```
Type: System.Collection.Generic.List<[Modules.Request](./Modules.Request)>

___
## CustomRequests
The list of all custom requests.
```csharp
public List<Request> CustomRequests { get; }
```
Type: System.Collection.Generic.List<[Modules.Request](./Modules.Request)>

___
## HasCustomRequests
Returns whether the GameManager has loaded any custom requests or not.
```csharp
public bool HasCustomRequests { get; }
```
Type: System.Boolean

<br><br><br>

# Methods
## ReloadRequests(bool)
Loads default and custom requests or reloads custom requests. Returns if it was successful
or not.
```csharp
public static bool ReloadRequests(bool calledFromCommand)
```
Type: System.Boolean
|  Parameter    		|   Description     									|
|:-------------:		|:-----------------										|
| calledFromCommand		| Whether it was called from the reload command or not.	|

___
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
| game			| The user's [Game](./Modules.Game), if successful. Otherwise, `null`.|

___
## SendEndGameMsg(Game)
Sends an Embed informing the user the game has ended to the game's channel.
```csharp
public static void SendEndGameMsg(Game game)
```
Type: void
|  Parameter    |   Description     										|
|:-------------:|:------------------										|
| game			| The [Game](./Modules.Game) you're sending the mesage for.	|

___
## EndGame(Game)
Closes the game specified. Return true if successful.
```csharp
public static bool EndGame(Game game)
```
Type: System.Boolean
|  Parameter    |   Description     								|
|:-------------:|:------------------								|
| game			| The [Game](./Modules.Game) you want to end.		|

___
## GetNewRequestEmbed(Game, KingdomStats, PersonalStats)
Returns the new request's embed.
```csharp
public static Embed GetNewMonthEmbed(Game game,
            KingdomStats kingdomStatsChanges = null,
            PersonalStats personalStatsChanges = null)
```
Type: Discord.Embed
|  Parameter    		|   Description     									|
|:-------------:		|:------------------									|
| game					| The [Game](./Modules.Game) you want the embed for.	|
| kingdomStatsChanges	| The [KingdomStats](./Modules.KingdomStats) of the previous [Request](./Modules.Request). |
| personalStatsChanges	| The [PersonalStats](./Modules.PersonalStats) of the previous [Request](./Modules.Request). |

___
## ResolveRequest(Game, bool)
Resolves the Request and then either ends the game or proceeds to the next request.
```csharp
public static void ResolveRequest(Game game, bool accepted)
```
Type: void
|  Parameter    |   Description     											|
|:-------------:|:------------------											|
| game			| The [Game](./Modules.Game) that needs its request resolved.	|
| accepted		| Whether the player accepted their last request or not.		|

___
## GetRandomRequest(Request.Source)
Returns a random request.
```csharp
public static Request GetRandomRequest(Request.Source source)
```
Type: [Modules.Request](./Modules.Request)
|  Parameter    |   Description     											|
|:-------------:|:------------------											|
| source		| The [Request.Source](./Modules.Request#source) from which the request will be drawn. |

___
## UpdateAge(Game)
Updates the player's age.
```csharp
public static void UpdateAge(Game game)
```
Type: void
|  Parameter	|   Description     													|
|:-------------:|:------------------													|
| game			| The [Game](./Modules.Game) of the player whose age is being updated.	|

___
## Save(Game)
Saves the game. Returns if it was successful.
```csharp
public static bool Save(Game game)
```
Type: System.Boolean
|  Parameter	|   Description     					|
|:-------------:|:------------------					|
| game			| The [Game](./Modules.Game) to save.	|

___
## Load(CommandHandler)
Loads a game.
```csharp
public static bool Load(CommandHandler cmdHandler)
```
Type: void
|  Parameter	|   Description     					|
|:-------------:|:------------------					|
| cmdHandler	| The [CommandHandler](./Modules.CommandHandler) used to call the load command.	|

___
## DiscardSave(ulong)
Discards the user's save file, if they have one.
```csharp
public static bool DiscardSave(ulong userID)
```
Type: void
|  Parameter	|   Description     									|
|:-------------:|:------------------									|
| userID		| The ID of the user whose save file you're deleting.	|