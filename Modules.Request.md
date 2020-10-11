The class that has all the information about the requests in the game.

#### Table of Contents
* [**Constructors**](#constructors)
	* [Request(string, Modules.Person, Game.KingdomStatsClass, Game.KingdomStatsClass, Game.PersonalStatsClass, Game.PersonalStatsClass)](#requeststring-modulesperson-gamekingdomstatsclass-gamekingdomstatsclass-gamepersonalstatsclass-gamepersonalstatsclass)
* [**Properties**](#properties)
	* [Question](#question)
	* [Person](#person)
	* [KingdomStatsOnAccept](#kingdomstatsonaccept)
	* [KingdomStatsOnReject](#kingdomstatsonreject)
	* [PersonalStatsOnAccept](#personalstatsonaccept)
	* [PersonalStatsOnReject](#personalstatsonreject)
	* [ResponseOnAccepted](#responseonaccepted)
	* [ResponseOnRejected](#responseonrejected)

# Constructors
## Request(string, Modules.Person, Game.KingdomStatsClass, Game.KingdomStatsClass, Game.PersonalStatsClass, Game.PersonalStatsClass)
```csharp
public Request(string question, Person person,
            Game.KingdomStatsClass kingdomStatsOnAccept,
            Game.PersonalStatsClass personalStatsOnAccept,
            Game.KingdomStatsClass kingdomStatsOnReject,
            Game.PersonalStatsClass personalStatsOnReject,
            string responseOnAccepted,
            string responseOnRejected)
```
| Parameter				| Description													|
|:---------:			|:-----------													|
| question				| The question the player sees when they receive the request.	|
| kingdomStatsOnAccept	| The [Game.KingdomStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Game.KingdomStatsClass) to be incremented if the request is accepted.		|
| personalStatsOnAccept	| The [Game.PersonalStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Game.PersonalStatsClass) to be incremented if the request is accepted.		|
| kingdomStatsOnReject	| The [Game.KingdomStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Game.KingdomStatsClass) to be incremented if the request is rejected.	|
| personalStatsOnReject	| The [Game.PersonalStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Game.PersonalStatsClass) to be incremented if the request is rejected.	|
| responseOnAccepted	| The response the player sees when they accept the request.	|
| responseOnRejected	| The response the player sees when they reject the request.	|
<br><br><br>

# Properties
## Question
The question the player sees when they receive the request.
```csharp
public string Question { get; }
```
Type: System.String

___
## Person
Returns the [Modules.Person](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Person) making the request.
```csharp
public Person Person { get; }
```
Type: [Modules.Person](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Modules.Person)

___
## KingdomStatsOnAccept
The [Game.KingdomStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Game.KingdomStatsClass) to be incremented if the request is accepted.
```csharp
public KingdomStatsClass KingdomStatsOnAccept { get; }
```
Type: [Game.KingdomStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Game.KingdomStatsClass)

___
## KingdomStatsOnReject
The [Game.KingdomStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Game.KingdomStatsClass) to be incremented if the request is rejected.
```csharp
public KingdomStatsClass KingdomStatsOnReject { get; }
```
Type: [Game.KingdomStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Game.KingdomStatsClass)

___
## PersonalStatsOnAccept
The [Game.PersonalStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Game.PersonalStatsClass) to be incremented if the request is accepted.
```csharp
public PersonalStatsClass PersonalStatsAccept { get; }
```
Type: [Game.PersonalStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Game.PersonalStatsClass)

___
## PersonalStatsOnReject
The [Game.PersonalStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Game.PersonalStatsClass) to be incremented if the request is rejected.
```csharp
public PersonalStatsClass PersonalStatsReject { get; }
```
Type: [Game.PersonalStatsClass](https://github.com/TryphonX/VoiceOfAKingdomDiscord/wiki/Game.PersonalStatsClass)

___
## ResponseOnAccepted
The response the player sees when they accept the request.
```csharp
public string ResponseOnAccepted { get; }
```
Type: System.String

___
## ResponseOnRejected
The response the player sees when they reject the request.
```csharp
public string ResponseOnRejected { get; }
```
Type: System.String

<br><br><br>