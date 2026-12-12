# Emoter GUI

Emoter is a FE GUI with a lot of animations you can play while moving, sitting or other things.

### What Emoter can do?
- Play FE animations, of course (**43** R6 animations AND more than **100** R15 animations)
- Highly configurable Button and animation functions
- Abibily to change animation speed. The number you write in the window is adding to the default speed, 
if you type negative number, it will make animation slower, but if summary speed will be negative, animation won't work, 
and if summary is 0, animation will stuck on first frames. 
- Gui will reappear on Player.CharacterAdded so it prevents Gui to disappear or stop working on death
- All anmations have Action3 or Action4 priority so it wont be replaced or conflicting with default animations
- You can loop unlooped anims by clicking RMB on them
- You can preview Animation by hovering on anim button
- Search animation you need (no need to follow the symbol case)
- Cool options: Pausing all animations, stopping all default animations, pausing default "Animate" script, falling and reversing animations
- Other color themes
- Saveable settings and position
- HotKeys
- Ability to use animation by entering its ID
- Added SGA - SpecificGameAnimations: file with Animations for some games. It will be places with emotes available in these places specifically.<br/>
I will add it manually and type available ones in README. Also you can add files for yourself in your files folder. More information [here](https://github.com/Fixel656/Roblox-Emotes-GUI-Script-R6-R15/blob/main/Documentations%20&%20Changelogs/Documentation%20&%20Tutorial.md). <br/>
(You can add your SGA in [Discussions](https://github.com/Fixel656/Roblox-Emotes-GUI-Script-R6-R15/discussions/categories/your-sga-specific-game-animations) so i can add it to Github)<br/>
- Emote wheel (Activate by <kbd>,</kbd> button. You can't edit emotes for it in Gui utself (at least for now), You'll need to edit files in EmoterData folder. (Gonna add a guide later).<br/>
- Hotkeys with Double hotkey support

### Video
I'm going to make a video about how this script works.<br/>
<br/>
   This script was based on Energize by illremember. Original: https://github.com/IlikeyocutgHAH12/FEEGGEG/blob/main/%5BFE%5D%20Energize%20Animation%20Gui.txt<br/>
<br/>

# AIDD (AnimationIdDetector)
  Animation Id detectormade to look and add Animations for games and other things.<br/>
<br>

### What AIDD can do?
- Detect animation Character currently playing or Animation object (Name, Id and Priority if detecting from Character)
- Choose Character do detect anims from By entering it's Name or write a path to it (game.workspace.Rig)
- Chose a path to search for Anim Objects in
- Preview detected anims
- Name and Id are copyable so you dont need to write it yourself
- Save and EXPORT anims to file as KeyframeSequences (KeyframeSequence will have it's Animation Id as Attribute)
- Easily add animations to Emoter GUI files

### Video
I'm going to make a video about how this script works.<br/>
<br/>