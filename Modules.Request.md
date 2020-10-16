The class that has all the information about the requests in the game.

#### Table of Contents
* [**Constructors**](#constructors)
	* [Request(string, Person, KingdomStats, KingdomStats, PersonalStats, PersonalStats, int, Source)](#requeststring-person-kingdomStats-kingdomStats-personalStats-personalStats-int-source)
* [**Properties**](#properties)
	* [Question](#question)
	* [Person](#person)
	* [KingdomStatsOnAccept](#kingdomstatsonaccept)
	* [KingdomStatsOnReject](#kingdomstatsonreject)
	* [PersonalStatsOnAccept](#personalstatsonaccept)
	* [PersonalStatsOnReject](#personalstatsonreject)
	* [ResponseOnAccepted](#responseonaccepted)
	* [ResponseOnRejected](#responseonrejected)
	* [Src](#src)
	* [Index](#index)
* [**Methods**](#methods)
	* [ToString()](#tostring)
	* [Parse(string)](#parsestring)
* [**Enums**](#enums)
	* [Source](#source)

# Constructors
## Request(string, Person, KingdomStats, KingdomStats, PersonalStats, PersonalStats, int, Source)
```csharp
public Request(string question, Person person,
            KingdomStats kingdomStatsOnAccept,
            PersonalStats personalStatsOnAccept,
            KingdomStats kingdomStatsOnReject,
            PersonalStats personalStatsOnReject,
            string responseOnAccepted,
            string responseOnRejected,
			int index,
			Source source)
```
| Parameter				| Description													|
|:---------:			|:-----------													|
| question				| The question the player sees when they receive the request.	|
| kingdomStatsOnAccept	| The [KingdomStats](./Modules.KingdomStats) to be incremented if the request is accepted.		|
| personalStatsOnAccept	| The [PersonalStats](./Modules.PersonalStats) to be incremented if the request is accepted.		|
| kingdomStatsOnReject	| The [KingdomStats](./Modules.KingdomStats) to be incremented if the request is rejected.	|
| personalStatsOnReject	| The [PersonalStats](./Modules.PersonalStats) to be incremented if the request is rejected.	|
| responseOnAccepted	| The response the player sees when they accept the request.	|
| responseOnRejected	| The response the player sees when they reject the request.	|
| index					| The request's index in the [GameManager](./Modules.GameManager)'s list.				|
| source				| The request's source.											|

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
Returns the [Person](./Modules.Person) making the request.
```csharp
public Person Person { get; }
```
Type: [Modules.Person](./Modules.Person)

___
## KingdomStatsOnAccept
The [KingdomStats](./Modules.KingdomStats) to be incremented if the request is accepted.
```csharp
public KingdomStats KingdomStatsOnAccept { get; }
```
Type: [Modules.KingdomStats](./Modules.KingdomStats)

___
## KingdomStatsOnReject
The [KingdomStats](./Modules.KingdomStats) to be incremented if the request is rejected.
```csharp
public KingdomStats KingdomStatsOnReject { get; }
```
Type: [Modules.KingdomStats](./Modules.KingdomStats)

___
## PersonalStatsOnAccept
The [PersonalStats](./Modules.PersonalStats) to be incremented if the request is accepted.
```csharp
public PersonalStats PersonalStatsAccept { get; }
```
Type: [Modules.PersonalStats](./Modules.PersonalStats)

___
## PersonalStatsOnReject
The [PersonalStats](./Modules.PersonalStats) to be incremented if the request is rejected.
```csharp
public PersonalStats PersonalStatsReject { get; }
```
Type: [Modules.PersonalStats](./Modules.PersonalStats)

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

___
## Src
The request's source.
```csharp
public Source Src { get; }
```
Type: [Modules.Request.Source](#source)

___
## Index
The request's index in the [GameManager](./Modules.GameManager)'s list.
```csharp
public int Index { get; }
```
Type: System.Int32

<br><br><br>

# Methods
## ToString()
Returns a string of the object's values.
```csharp
public override string ToString()
```
Type: System.String

___
## Parse(string)
Parses a string into a Request object.
```csharp
public static Request Parse(string s)
```
Type: [Modules.Request](./Modules.Request)
| Parameter		| Description				|
|:---------:	|:--------------			|
| s				| The string to parse.		|

<br><br><br>

# Enums
## Source
The 3 possible request sources.
```csharp
public enum Source
{
	Default,
	Custom,
	Mixed
}