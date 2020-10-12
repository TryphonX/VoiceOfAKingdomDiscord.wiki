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
	* [Operator +](#operator+)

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

<br><br><br>

# Properties
## Happiness
The player's happiness.
```csharp
[Range(0, 100)]
public short Happiness { get; set; }
```
Type: System.short

___
## Charisma
The player's charisma skill.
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

<br><br><br>

# Overloads
## Operator +
Adds up two PersonalStatsClass instances' stats. 
```csharp
public static PersonalStatsClass operator +(PersonalStatsClass personalStats, PersonalStatsClass incPersonalStats)
```
Type: [Game.PersonalStatsClass](./Modules.Game.PersonalStatsClass)