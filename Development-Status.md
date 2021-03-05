## Overall

ModComponent is in active development, so things are changing constantly. This page gives details on the progress of its development.

## Icons

It is a known issue that the mod isn't applying any external images to the clothing menu. I have fixed this on my local build. It will be part of the next update.

## Alcohol

Currently, the alcohol feature causes the game to glitch out, so I disabled it. You can still assign an item to have alcohol in your json files, but the items will be treated as non-alcoholic until the alcohol feature is fixed.

## Behavioral Components

These should be working, but I haven't tested all of them. As part of updating ModComponent to run on Il2Cpp, I've added a Millable Component which allows an item to be repaired at the Milling Machine in Bleak Inlet.

## Blueprints

The blueprint feature seems fully functional. The format for the jsons is unlikely to change unless an issue is discovered or a game update adds a new feature.

## Clothing

Clothing is mostly functional. There are a few issues I'm addressing.

## Explosives

These are early in development.

## Food and Cookable Items

These items can consumed without issue.

## Gear Spawns

Gear spawns and loot table alterations seem to be working great. Unless an issue is uncovered, it is unlikely that the format for this will change at all.

## JSON files

Due to unfortunate circumstances, mod components must be added outside of Unity Editor with a JSON file for each item. This will not change, but the format of these files may undergo significant changes as development progresses. 

However, there are some benefits to this separation. Asset bundles only need to be repackaged when the game's version of Unity changes. Users can also edit individual item properties more easily and without having Unity installed.

## Implementations

These are currently nonfunctional.

## Porting Item Packs

Several Item Packs have already been ported, and others are in-progress. Most receive an upgrade whenever I port them.

## Rifle Component

Due to an abundance of other work, this has been marked as a low priority.

## Saving

I have not noticed any significant issues, but don't use this mod unless you're prepared for the possibility that you could lose your save.

## Servings

There is currently a bug affecting the Servings feature. It has been disabled for the moment. However, I am working on a fix.

## Skills

External skills currently have a major issue and are disabled for the time being.

## Tools

Has been programmed in and lightly tested. JSON format may change significantly.