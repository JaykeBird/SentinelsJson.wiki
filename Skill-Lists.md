One of the flexible aspects of the Sentinels system is the skills mechanic. While there's a commonly used short list of skills, such as Awareness and Sense Motive, each game and indeed each character could also include some skills or not include others. Some of these can become fairly unique, such as a very specific knowledge skill.

This poses a problem unique to SentinelsJson that isn't present in PathfinderJson and 5eJson: being able to select which skills to use in what game.

The solution used here is to provide different templates which can be applied to each character sheet. Each template is called a "skill list". SentinelsJson comes pre-built with 3 included, but it is possible for users to create and edit their own.

## Built-in skill lists

SentinelsJson comes with 3 skill lists built-in. At the time of character creation, one of these options below can be selected. The [skill list files can be viewed online](https://github.com/JaykeBird/SentinelsJson/tree/master/SentinelsJson/SkillsLists) as well.

- **Standard/Full** - based upon the skill list found in the Sentinels master document
- **Simplified** - a newer, shorter skill list built by Jayke R. Huempfner; aims to be a friendlier list for newcomers
- **Pathfinder** - the Pathfinder 1e list adapted to the Sentinels system

There is also a **None** option, which simply is an empty skill list.

Later versions of SentinelsJson may add more built-in skill lists or tweak the existing ones, based upon what requests I receive.

## Visual editor

SentinelsJson 1.0 will include a visual editor to allow users to create and edit skill lists within the program itself. Documentation will be updated here when this feature is implemented.

## Manually editing a JSON file

With SentinelsJson 0.8.1 and later (where the Skills tab and skill lists are added), skill lists can be created manually by writing your own JSON file.

To get started, it's highly recommended to use one of the [built-in skill lists](https://github.com/JaykeBird/SentinelsJson/tree/master/SentinelsJson/SkillsLists) as a basis. From there, you can see how these list files are built and make tweaks to fit your character or campaign.

A skill list JSON file contains two top-level elements:

The *name* element, which is simply a string that gives a name to the skill list.
The *skills* element, which contains the full list (array) of skills that are included with this skill list.

It looks something like this:

```JSONC
{
"name": "Skill List Name Here",
"skills" : [
    // skills go here
] }
```

Each skill element inside the skills array look like this. I'll explain the elements afterwards:

```JSON
{"name": "computers", "displayName": "Computer Use", "modifier": "INT", "infoUrl": "https://docs.google.com/document/d/1A-FqE9jY2mXs4sqmp2agonRVa_aq6qndqUbxeNgRMIE/"},
```

As you can see, we have the following sub-elements:

- Name: the name of the skill. This is the name that SentinelsJson uses to load this skill from character sheets, and is also the name displayed to the user if a DisplayName is not set.
    - Do not use spaces and avoid punctuation with the name; also, the first letter should be lowercase (SentinelsJson will capitalize the first letter for you automatically).
    - If you need to display spaces or punctuation to the user, use DisplayName to change how the skill is displayed in the UI.
- DisplayName: if present, the name that will be displayed to the user in the UI. This is not required; if not present, the Name will be displayed.
- Modifier: by default, the modifier that should be used for this skill. Users are able to set the skill to use a different modifier, but this is the default modifier that all character sheets start with. See the Modifiers section below for more details.
- InfoUrl: the webpage to open if the user wants more information about this particular skill. This webpage should explain more about what the skill is, what it can accomplish, and potentially some DCs or suggestions for gamemasters about the skill.

For each skill you want to include in the skill list, make a new line of that above skill element. Each line should be placed in between the square brackets of the "skills" element.

Thus, the final result of a skill list file should look something like this:

```JSONC
{
"name": "My Skill List",
"skills" : [
    {"name": "athletics", "modifier": "AGI", "infoUrl": "http://example.com/athletics"},
    {"name": "diplomacy", "modifier": "CHA", "infoUrl": "http://example.com/diplomacy"},
    {"name": "handleAnimal", "displayName": "Handle Animal", "modifier": "CHA", "infoUrl": "http://example.com/handleAnimal"},
    // and so on ...
] }
```

## Modifiers

Sentinels has 7 base abilities. Each skill is associated with 1 (or 2) such base abilities; when the user wants to use this skill, they add that associated ability's modifier value to their roll.

Sentinels's 7 abilities are:

- Strength (**STR**)
- Perception (**PER**)
- Endurance (**END**)
- Charisma (**CHA**)
- Intellect (**INT**)
- Agility (**AGI**)
- Luck (**LUK**)

To associate a skill in the skill list file with a particular ability, use that ability's 3-letter abbreviation in that skills Modifier element.

### Power stat

Users also select one of these 7 abilities (almost always PER, CHA, or INT) as their character's "power stat". The "power stat" helps describe where or how the character derives their supernatural powers from; this is similar to how different magic-using classes in Pathfinder or D&D use a different ability as their spellcasting ability score. In the UI, the power stat is denoted by a checkbox next to that particular base ability. Some skills, such as Power Use, are associated with whatever ability happens to be character's power stat. To set this in the skill list editor, you can set that skill's Modifier to be "**POW**".

### Skills with 2 base abilities

Sentinels is also unique in that some skills are actually associated with two abilities, rather than just 1. Other systems, such as D&D 5e, will sometimes see players roll a skill while adding the modifier of a different ability than that skill is usually associated with, but Sentinels has this option baked in as a default.

Unfortunately, SentinelsJson is not designed to handle this scenario, as it is truly unique to the Sentinels system. For skills where there are 2 associated abilities, 1 of those was selected for the built-in lists. Entering in two modifiers into the Modifier element will not work and will instead cause that skill to not appear in the UI. Users are always able to change which ability to associate with any skill though, so they can swap out the selected ability for the other that is asked for at the time.