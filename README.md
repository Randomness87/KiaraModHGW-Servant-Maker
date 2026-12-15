# Randoms-ServantMaker 1.5.5

Built for KiaraMod - The Night the Grail Fills. This mod is independent of the Original TNGF by CupKnight, only meant for Kiaramod. 
Compatible with VykosX-ManaTransfer (Optional)
Created by @Randomness87

## Installation Guide

1. Before installing, I recommend you finish any currently ongoing lives, & create a Backup of your current data. If you want to reduce to risk of any problems even more, I personally recommend creating an entire duplicate of the game specifically to run the Servant Maker on. 
This Mod is still rough around the edges, & I do not know every bug it may have. Corruption & Data loss could be a risk, I am not sure, use with caution.

2. Start 'Play with Custom Mods.cmd" (or platform equivalent), select KiaraMod. Open Mods → Install ZIP → Select Randoms-ServantMaker-1.5.5.zip → If you download any later versions of this in the future, make sure to disable the previous, Custom Servants will persist.

3. Enable & apply the selection, the game will automatically reload. Check that the Maker header shows 1.5.5.

(This ZIP contains the complete standalone mod. It needs no previous version, separate patch or build step.)

## How to use

The Servant Maker will now be active, and appear in the upper middle of the screen. Selecting this button will open the Servant Maker tab. 

# + New Servant

Open the roster to see portraits, classes, fame and availability. Search by name, class or title. Choose a Servant to edit, + New Servant for a blank form or Fill example for a pre-filled draft.

Delete Servant permanently removes the selected custom entry after confirmation and reloads the game. Export your roster first. Older saves, bonds and relics may still need that Servant. Use Archived under Summoning Availability to keep those references working. Deleting leaves portrait files alone.

## Identity
Includes all the basic Servant information like True Name, Class, Title, etc.

# Class
The Ruler, Moon Cancer, Foreigner have multiple Class Abilities to choose from.

# Relic Hunt Group
Selecting a Relic Hunt group will make it easier to come get your servant. Even if it doesn't necessarily fit, I recommend choosing one, as I have yet to make a way to add custom Relic Groups.

# Homeland
N/A Provides no Homeland Boost anywhere. You may select either a specific location e.g Athens, or an Entire Region, Regions apply the buff to anywhere within that region e.g United Kingdom = London, Edinburgh, etc.
| Rank | E | D | C | B | A | EX |
| --- | --- | --- | --- | --- | --- | --- |
| Value | 1 | 3 | 5 | 8 | 12 | 16 |


## Skills 

You may give your servant up to a total of 5 skills. Note that Avenger & Ruler Class servants will be auto forced the class skills they require, which do count towards this total.
Opponents learn class skills when they identify the Servant.

There are 4 Skill types
- Standard : Basic, 1 Effect Skills such as Riding, Presence Concealment, etc. Sorted by effect.
- Enhanced : More powerful skills & personal variants. E.g "Shukuchi" grants evasion. But "Shukuchi - Okita" adds additional power based on NP rank.
- Unique : Skills which typically grant special actions or otherwise contain unique functionality. Still under testing, not sure how all of these function fully.
- Custom : Custom Skills made by the player. See "Skill Creator" below.

## Skill Creator
Update 1.5.5 introduces the Custom Skill Creator Tab. Located within the Servant Maker, selecting the "Skill Creator" button switches to a separate tab within the S.M that allows for the creation of Custom Skills. These skills can then be applied to Custom Servants.

Skills are saved locally in the same Browser Profile. Export skills separately to back up as needed. Importing merges same-named skills, but requires confirmation before overwriting.

# Catalyst
Purely cosmetic, just flavor text, but can help discern which servant you might end up summoning in a run. 

# Portrait
Make sure to create a folder named "custom-servants" in kiara/assets/portraits/, and save your image as a webp. Simple type the file name to use.

# Availability
Normal - Added to the random servant pool. Can be summoned by the Player & Enemy Masters. Can be obtained through relic hunts, provided you've assigned a Hunt Group. 

Normal Pool + Free Catalyst - Same as Normal, but the Catalyst will be freely available upon summoning screen, effective a "Bond Summon" for guaranteed use.
Can still be summoned by others if you do not summon them.

Archived - Disables the Servant without deleting their info. Removes them from the summoning pool for both Player & Enemy. 


## Noble Phantasm

# NP Type
Select the Servants NP Type, these determine its effects in game, and have a brief description of any specific effects. E.g Anti-Unit are cheaper on mana, but loose clash to Anti-Army more often.
"Special NPs" act like Anti-Unit for Clashing, but can have various effects. For now, it can be selecting from the base effects, or borrow the NP abilities of other servants with Special NPs (Medea, Angra Mainyu, Sherlock Holmes, Circe, Solomon, & Alcides - Note for some reason Arash's Stella is its own specially coded effect, thus  it is not an option.)

## Dialogue
Summoning Line - Self Explanatory
Memory I/II/II - Dialogue for the "Talk To xxx" Option.
Defeat - Death Line
Victory - Farewell Line
Each optional line accepts up to 160 characters. Enter the words alone. Kiara supplies the speaker name. Leaving a field blank preserves the previous behavior.

## Mana Transfer

If you have VykosX-ManaTransfer installed & enabled, you can choose to enable Mana Transfer for this servant. Intended only for Adult Servants. "First Transfer Line" is the dialogue for your "First Time" with them.

## Saving, Importing & Exporting
Save & Reload - Saves the Servant & loads them into the Servant Pool during restart. 
Export - Export your current list of Custom Servants as a Json
Import - Import Custom Servants from a Json - Make sure you trust who you get it from if its not yours.

## Incarnation
Incarnating a Custom Servant, so far, works completely fine. However there won't necessarily be anything unique, as all Incarnations overall use the same framework, so I have yet to see how to add any special incarnation events or dialogue.
