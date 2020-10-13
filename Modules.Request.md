The class that has all the information about the requests in the game.

#### Table of Contents
* [**Constructors**](#constructors)
	* [Request(string, Modules.Person, KingdomStatsClass, KingdomStatsClass, PersonalStatsClass, PersonalStatsClass)](#requeststring-person-kingdomstatsclass-kingdomstatsclass-personalstatsclass-personalstatsclass)
* [**Properties**](#properties)
	* [Question](#question)
	* [Person](#person)
	* [KingdomStatsOnAccept](#kingdomstatsonaccept)
	* [KingdomStatsOnReject](#kingdomstatsonreject)
	* [PersonalStatsOnAccept](#personalstatsonaccept)
	* [PersonalStatsOnReject](#personalstatsonreject)
	* [ResponseOnAccepted](#responseonaccepted)
	* [ResponseOnRejected](#responseonrejected)
* [**Enums**](#enums)
	* [Source](#source)

# Constructors
## Request(string, Person, KingdomStatsClass, KingdomStatsClass, PersonalStatsClass, PersonalStatsClass)
```csharp
public Request(string question, Person person,
            KingdomStatsClass kingdomStatsOnAccept,
            PersonalStatsClass personalStatsOnAccept,
            KingdomStatsClass kingdomStatsOnReject,
            PersonalStatsClass personalStatsOnReject,
            string responseOnAccepted,
            string responseOnRejected)
```
| Parameter				| Description													|
|:---------:			|:-----------													|
| question				| The question the player sees when they receive the request.	|
| kingdomStatsOnAccept	| The [KingdomStatsClass](./Modules.KingdomStatsClass) to be incremented if the request is accepted.		|
| personalStatsOnAccept	| The [PersonalStatsClass](./Modules.PersonalStatsClass) to be incremented if the request is accepted.		|
| kingdomStatsOnReject	| The [KingdomStatsClass](./Modules.KingdomStatsClass) to be incremented if the request is rejected.	|
| personalStatsOnReject	| The [PersonalStatsClass](./Modules.PersonalStatsClass) to be incremented if the request is rejected.	|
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
Returns the []Person](./Modules.Person) making the request.
```csharp
public Person Person { get; }
```
Type: [Modules.Person](./Modules.Person)

___
## KingdomStatsOnAccept
The [KingdomStatsClass](./Modules.KingdomStatsClass) to be incremented if the request is accepted.
```csharp
public KingdomStatsClass KingdomStatsOnAccept { get; }
```
Type: [Modules.KingdomStatsClass](./Modules.KingdomStatsClass)

___
## KingdomStatsOnReject
The [KingdomStatsClass](./Modules.KingdomStatsClass) to be incremented if the request is rejected.
```csharp
public KingdomStatsClass KingdomStatsOnReject { get; }
```
Type: [Modules.KingdomStatsClass](./Modules.KingdomStatsClass)

___
## PersonalStatsOnAccept
The [PersonalStatsClass](./Modules.PersonalStatsClass) to be incremented if the request is accepted.
```csharp
public PersonalStatsClass PersonalStatsAccept { get; }
```
Type: [Modules.PersonalStatsClass](./Modules.PersonalStatsClass)

___
## PersonalStatsOnReject
The [PersonalStatsClass](./Modules.PersonalStatsClass) to be incremented if the request is rejected.
```csharp
public PersonalStatsClass PersonalStatsReject { get; }
```
Type: [Modules.PersonalStatsClass](./Modules.PersonalStatsClass)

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