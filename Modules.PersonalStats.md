#### Table of Contents
* [**Constructors**](#constructors)
	* [PersonalStats()](#personalstats)
	* [PersonalStats(short, short)](#personalstatsshort-short)
* [**Properties**](#properties)
	* [Happiness](#happiness)
	* [Charisma](#charisma)
* [**Methods**](#methods)
	* [IncValues(short, short)](#incvaluesshort-short)
	* [ToString()](#tostring)
	* [Parse(string)](#parsestring)
* [**Overloads**](#overloads)
	* [operator +](#operator+)

# Constructors
## PersonalStats()
Creates a PersonalStats instance with random property values.
```csharp
public PersonalStats()
```

___
## PersonalStats(short, short)
Creates a PersonalStats instance with specific values.
```csharp
public PersonalStats(short happiness = 0, short charisma = 0)
```
| Parameter	| Description					|
|:---------:|:--------------				|
| happiness	| The player's happiness.		|
| charisma	| The player's charisma skill.	|

<br><br><br>

# Properties
## Happiness
The player's happiness.
> Note: This property has a range from 0 to 100.
```csharp
[Range(0, 100)]
public short Happiness { get; set; }
```
Type: System.short

___
## Charisma
The player's charisma skill.
> Note: This property has a range from 0 to 100.
```csharp
[Range(0, 100)]
public short Charisma { get; set; }
```
Type: System.short

<br><br><br>

# Methods
## IncValues(short, short)
Increments the values of its instance accordingly.
```csharp
public void IncValues(short happiness = 0, short charisma = 0)
```
Type: void
| Parameter		| Description						|
|:---------:	|:--------------					|
| happiness		| The happiness to be added.		|
| charisma		| The charisma skill to be added.	|

___
## ToString()
Returns a string of the object's values.
```csharp
public override string ToString()
```
Type: System.String

___
## Parse(string)
Parses a string into a PersonalStats object.
```csharp
public static PersonalStats Parse(string s)
```
Type: [Modules.PersonalStats](./Modules.PersonalStats)
| Parameter		| Description				|
|:---------:	|:--------------			|
| s				| The string to parse.		|

<br><br><br>

# Overloads
## operator +
Adds up two PersonalStats instances' stats. 
```csharp
public static PersonalStats operator +(PersonalStats personalStats, PersonalStats incPersonalStats)
```
Type: [Modules.PersonalStats](./Modules.PersonalStats)
