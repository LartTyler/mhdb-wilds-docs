[Mission]: #missions

# Missions
## Properties
```json
{
    "kind": "main",
    "objective": {
        "kind": "kill",
        "location": {
            "id": 2,
            "name": "Windward Plains"
        },
        "target": {
            "monster": {
                "species": "amphibian",
                "name": "Chatacabra",
                "id": 24,
                "gameId": 33
            },
            "count": 1,
            "objective": {
                "id": 118
            },
            "id": 118
        },
        "id": 118
    },
    "gameId": 0,
    "title": "Desert Trotters",
    "description": "Beyond an uninhabited expanse to the [...]",
    "sort": 0,
    "chapter": {
        "major": 1,
        "minor": 1
    },
    "rewards": {
        "mission": {
            "id": 37
        },
        "zenny": 0,
        "hunterRankPoints": 0,
        "guildPoints": 10,
        "items": [
            {
                "item": {
                    "id": 4,
                    "gameId": 5,
                    "rarity": 3,
                    "name": "Max Potion",
                    "description": "Fully restores health and temporarily maximizes the size of your Health Gauge.",
                    "value": 210,
                    "carryLimit": 2,
                    "icon": {
                        "id": 13,
                        "kind": "pill",
                        "colorId": 10,
                        "color": "yellow"
                    }
                },
                "amount": 3,
                "chance": 100,
                "id": 538
            },
            [...]
        ],
        "id": 92
    },
    "id": 37
}
```
> An example `Mission` object. Some fields have been truncated or removed to show only fields present on _all_ missions.

A [union type](#union-types), identified by the `kind` field.

|Property|Type|Description|
|---|---|---|
|id|Integer|The mission's ID|
|gameId|[GameId](#gameid)|The ID used by the game files to identify the mission; unique only for missions with the same [`kind`](#mission-types)|
|kind|Discriminant<[MissionKind](#mission-types)>|The discriminant for the [tagged union](#union-types)|
|title|String|The mission's title|
|description|String|The mission's description|
|chapter|Option<[MissionChapter](#missionchapter)>|The chapter that the mission belongs to|
|sort|Integer|The sorting order used to display the mission list in-game|
|objective|Option<[MissionObjective](#missionobjective)>|The mission's objective definition; usually only applies to hunts or collection missions|
|rewards|Option<[MissionRewards](#missionrewards)>|The items, zenny, etc. given by the mission on completion|

### MissionChapter
|Property|Type|Description|
|---|---|---|
|major|Integer|The main portion of the chapter|
|minor|Integer|The sub-chapter portion of the chapter|

### MissionObjective
|Property|Type|Description|
|---|---|---|
|kind|[ObjectiveKind](#objectivekind)|The goal type of the objective|
|requirements|[ObjectiveRequirements](#objectiverequirements)|Any restrictions controlling when the mission can be started|
|target|[ObjectiveTarget](#objectivetarget)|The target or goal of the mission|
|location|[Location](#locations)|The primary location where the mission takes place|

#### ObjectiveKind
An enumerated value, one of the following:

|||||
|-|-|-|-|
|hunt|kill|capture|
|collect|transport|arena|
|boss-rush|repel||

#### ObjectiveRequirements
|Property|Type|Description|
|---|---|---|
|maxPlayers|The maximum number of players allowed in the mission|
|hunterRank|The minimum hunter rank required to accept the mission|

#### ObjectiveTarget
A [union type](#union-types), identified by the `kind` field.

|Property|Type|Description|
|---|---|---|
|kind|Discriminant<[ObjectiveTargetKind](#objective-target-types)>|The discriminant for the [tagged union](#union-types)|

##### Objective Target Types
The discriminant for the [ObjectiveTarget](#objectivetarget) [tagged union](#union-types).

|Value|Subtype|
|---|---|
|monster|[MonsterObjectiveTarget](#monsterobjectivetarget)|

###### MonsterObjectiveTarget
|Property|Type|Description|
|---|---|---|
|monster|[Monster](#monsters)|The targeted monster|
|count|Integer|The number of monsters that are being targeted|

### MissionRewards
|Property|Type|Description|
|---|---|---|
|zenny|Integer|The amount of zenny awarded by the mission|
|hunterRankPoints|The amount of hunter rank points awarded by the mission|
|guildPoints|The amount of guild points awarded by the mission|
|items|Array<[MissionItemReward](#missionitemreward)>|An array of items awarded by the mission|

#### MissionItemReward
|Property|Type|Description|
|---|---|---|
|item|[Item](#items)|The item given by the reward|
|amount|The number of items given|
|chance|Percent|The chance that the reward is chosen|

### Mission Types
The discriminant for the [Mission](#missions) [tagged union](#union-types). Note that some variants share a type
definition; in such cases, the variants will link to the same subtype.

|Value|Subtype|<div style="display: inline-block; width: 40px;"></div>|Value|Subtype|
|---|---|-|---|---|
|main|[ActivityMission](#activitymission)||side|[ActivityMission](#activitymission)|
|extra|[ActivityMission](#activitymission)|||
|optional|[QuestMission](#questmission)||assignment|[QuestMission](#questmission)|

#### ActivityMission
```json
{
    "tasks": [
        {
            "label": "Follow the girl",
            "id": 1311
        },
        [...]
    ],
}
```
> An example `ActivityMission`. Fields have been omitted to show only those added to `ActivityMission` objects.

|Property|Type|Description|
|---|---|---|
|tasks|Array<[ActivityMissionTask](#activitymissiontask)>|An array of tasks the player must follow to complete the mission|

##### ActivityMissionTask
|Property|Type|Description|
|---|---|---|
|id|Integer|The task's ID|
|label|String|The task's label/description|

#### QuestMission
```json
{
    "clientName": "Alma (Avis Unit)",
    "level": 1,
    "icon": "quest",
    "timeLimitMinutes": 50,
    "lives": 3
}
```
> An example `QuestMission`. Fields have been omitted to show only those added to `QuestMission` objects.

|Property|Type|Description|
|---|---|---|
|clientName|String|The name of the NPC that gives the mission|
|level|Integer|The mission's level|
|icon|Enum<[MissionIconKind](#missioniconkind)>|The mission's icon|
|timeLimitMinutes|Integer|The maximum mission duration, in minutes|
|lives|Integer|The number of faints allowed before the mission is failed|

##### MissionIconKind
An enumerated value, one of the following:

|||
|-|-|
|quest|guild-mark|
|question-mark||

## List all missions
```shell
curl "{{URL}}/en/missions
```

> Returns an array of [Mission] objects.

```json
[
    {
        "kind": "main",
        "tasks": [
            {
                "label": "Follow the girl",
                "id": 1311
            },
            [...]
        ],
        "objective": {
            "kind": "kill",
            "location": {
                "id": 2,
                "name": "Windward Plains"
            },
            "target": {
                "monster": {
                    "species": "amphibian",
                    "name": "Chatacabra",
                    "id": 24,
                    "gameId": 33
                },
                "count": 1,
                "objective": {
                    "id": 118
                },
                "id": 118
            },
            "id": 118
        },
        "gameId": 0,
        "title": "Desert Trotters",
        "description": "Beyond an uninhabited expanse to the [...]",
        "sort": 0,
        "chapter": {
            "major": 1,
            "minor": 1
        },
        "rewards": {
            "mission": {
                "id": 37
            },
            "zenny": 0,
            "hunterRankPoints": 0,
            "guildPoints": 10,
            "items": [
                {
                    "item": {
                        "id": 4,
                        "gameId": 5,
                        "rarity": 3,
                        "name": "Max Potion",
                        "description": "Fully restores health and temporarily maximizes the size of your Health Gauge.",
                        "value": 210,
                        "carryLimit": 2,
                        "icon": {
                            "id": 13,
                            "kind": "pill",
                            "colorId": 10,
                            "color": "yellow"
                        }
                    },
                    "amount": 3,
                    "chance": 100,
                    "id": 538
                },
                [...]
            ],
            "id": 92
        },
        "id": 37
    },
    [...]
]
```

This is a list endpoint, and supports [filtering](#filterin-objects-in-the-response).

##### HTTP Request
`GET {{URL}}/{locale}/missions`

## Retrieve a mission
```shell
curl "{{URL}}/en/missions/37
```

> Returns a single [Mission] object.

```json
{
    "kind": "main",
    "tasks": [
        {
            "label": "Follow the girl",
            "id": 1311
        },
        [...]
    ],
    "objective": {
        "kind": "kill",
        "location": {
            "id": 2,
            "name": "Windward Plains"
        },
        "target": {
            "monster": {
                "species": "amphibian",
                "name": "Chatacabra",
                "id": 24,
                "gameId": 33
            },
            "count": 1,
            "objective": {
                "id": 118
            },
            "id": 118
        },
        "id": 118
    },
    "gameId": 0,
    "title": "Desert Trotters",
    "description": "Beyond an uninhabited expanse to the [...]",
    "sort": 0,
    "chapter": {
        "major": 1,
        "minor": 1
    },
    "rewards": {
        "mission": {
            "id": 37
        },
        "zenny": 0,
        "hunterRankPoints": 0,
        "guildPoints": 10,
        "items": [
            {
                "item": {
                    "id": 4,
                    "gameId": 5,
                    "rarity": 3,
                    "name": "Max Potion",
                    "description": "Fully restores health and temporarily maximizes the size of your Health Gauge.",
                    "value": 210,
                    "carryLimit": 2,
                    "icon": {
                        "id": 13,
                        "kind": "pill",
                        "colorId": 10,
                        "color": "yellow"
                    }
                },
                "amount": 3,
                "chance": 100,
                "id": 538
            },
            [...]
        ],
        "id": 92
    },
    "id": 37
}
```

Retrieves a single mission by its ID.

##### HTTP Request
`GET {{URL}}/{locale}/missions/{id}`

|Parameter|Type|Description|
|---|---|---|
|id|Integer|The mission's ID|