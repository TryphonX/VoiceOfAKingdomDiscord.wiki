#### Table of Contents
* [**Constructors**](#constructors)
	* [PersonalStatsClass()](#personalstatsclass)
	* [PersonalStatsClass(short, short)](#personalstatsclassshort-short)
* [**Properties**](#properties)
	* [Happiness](#happiness)
	* [Charisma](#charisma)
* [**Methods**](#methods)
	* [IncValues(short, short)](#incvaluesshort-short)
* [**Overloads**](#overloads)
	* [operator +](#operator+)

# Constructors
## PersonalStatsClass()
Creates a PersonalStatsClass instance with random property values.
```csharp
public PersonalStatsClass()
```

___
## PersonalStatsClass(short, short)
Creates a PersonalStatsClass instance with specific values.
```csharp
public PersonalStatsClass(short happiness = 0, short charisma = 0)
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
public void IncValues(short incHappiness = 0, short incCharisma = 0)
```
Type: void
| Parameter		| Description						|
|:---------:	|:--------------					|
| incHappiness	| The happiness to be added.		|
| incCharisma	| The charisma skill to be added.	|

<br><br><br>

# Overloads
## operator +
Adds up two PersonalStatsClass instances' stats. 
```csharp
public static PersonalStatsClass operator +(PersonalStatsClass personalStats, PersonalStatsClass incPersonalStats)
```
Type: [Modules.PersonalStatsClass](./Modules.PersonalStatsClass)
