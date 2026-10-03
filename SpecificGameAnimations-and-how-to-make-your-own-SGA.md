# Documentation & Tutorial

## SGA (Specific Game Animations) and how it works
<br>
(All information on how to make you own file is lower)<br>
<br>
All data stored in:<br>

- Files in SpecificGameAnimations folder in my Github repository
- Files in (Workspace folder of your executor)/EmoterData/SpecificAnims
- CustomAnims.json file in (Workspace folder of your executor)/EmoterData<br>

  Each file in these folders made for each game and NECESSARILY need to have an GameId of a game in name of file you need (Except for CustomAnims.json file, it was made for animations playable on ANY game an dyou need to made this file by yourself)<br>
  and formated as JSON.<br>
<br>

  There are 4 categories in file:
  - "CustomEmotes": Category with Animations you can play
  - "DefaultAnims": Category with default anims for each game (like run, walk, fall, etc.) made for options like Stop Default Anims. Kinda useless for now as i didn't make a function to disable custom Animate scripts maded by developers of their game yet<br>
  (By the way "Animate" is a (mostly) local script that handles character's animation on running, jumping and other moves. In some places developers may make their own Animate scripts and call them other names, like Nullscape or Blade Ball).
  - "ToolActionAnims": White list of animations that will be always played even if you playing an emote. Made mostly for animations where you act with tool or attacking with/without it (You can turn it off in settings).
  - "ToolIdleAnims": Another white list of animations that will be always played even if you playing an emote. Made mostly for animations whe you just holding tool (You can turn it off in settings as well).
  - "EmoteWheelEmotes": Category with emotes you want to set for your emote wheel.<br>
<br>
Also, "EmoteWheelEmotes" Category in CustomAnims.json file is separated by two other Categories: "R6EmoteWheelEmotes" and "R15EmoteWheelEmotes". First one is for R6 anims and second one is for R15.<br>
<br>
All data in files looks like this:
    
```json
{
	"CustomEmotes": [
	["Idle", "Idle", "Spec", 1, 180435571, 0.1, 1, "PriorLow", true],
	["Walk", "Walk", "Spec", 1, 13772468608, 0, 2, "PriorHigh", false]
	],
	"DefaultAnims": 
		["16738351181", "13772468608"],
	"ToolActionAnims": 
		["180435792", "13772468608"],
	"ToolIdleAnims": 
		["13772468608"],
	"EmoteWheelEmotes": {
"Emote1": "R6Wave", "Emote2": "SpecFrontflip", "Emote3": "SpecRambunctious", "Emote4": "SpecRussianKick", "Emote5": "SpecBunnyHop", "Emote6": "SpecNosferatuRun", "Emote7": "SpecNosferatuFly", "Emote8": "SpecChickenDance"
	},
	"AdditionalData": {
		"DefaultWalkSpeed": 24, "AnimationHandlerName": "Animator"
	}
}
```

Let's look at each category.<br>
<br>

### CustomEmotes
Each Emote in this category looks like this:<br>
<img width="1025" height="99" alt="Безымянный" src="https://github.com/user-attachments/assets/72daf536-23ef-4341-9927-5e047917ddd4" /><br>

1. ButtonName: Name of button in GUI. Needed for EmoteWheel and other things (Highly reccomended to have special name to avoid errors)<br>

2. ButtonText: Text shown on Button in GUI.<br>

3. ScrollingFrameType: Type of ScrollingFrame on which the button will be located: R6, R15, or Spec (Specific). R6 and R15 ScrollingFrames are frames with default emotes or emotes playable on ALL games. Not recommended for SGA, better use it for CustomAnims.json file. 
Spec is Scrolling frame made specially for SGA <br>

4. LayoutOrder: Layout Order of GUI, Group of Emotes in which animation will be located (1 - Dances, 2 - Actions, 3 - Walk&Run, 4 - Weird, 5 - Poses&Idles, 6 - Attack) <br>

5. AnimationId: Id of animation you want to add. Make sure its not made and added to Roblox by you;<br>

6. FadeTime: Fade time of animation (if set to 0, animation will start playing instantly) <br>

7. AnimationSpeed: Speed of animation<br>

8. AnimationType: Type of animation. It's actually kinda complicated, because words in it works like tags.<br>
 - Priority: "PriorLow" sets priority to Action3, "PriorHigh" sets priority to Action4. If you don't know what that means, go to official Roblox documentation: https://create.roblox.com/docs/reference/engine/classes/AnimationTrack<br>
 - Pause: If you type "Pause" word in string, it will automatically pause in the TimePosition of seconds you type right after "Pause" word (Default is 1), whick is useful for some animations (Used in DeathRagdoll for R15 and Scared for R6).<br>
 - Running: This type with "Running" word makes animation play when your character is running and stops when it standing. Also, the speed of animation is equivalent to your character's speed (in settings you always can disable stopping animation when character is jumping/falling or climbing). The number you type right after "Running" word is a minimum WalkSpeed required for animation to play (very helpful when you add Sprint animations).
 - Idle: This type makes the opposite: animation is playing when standing and stops when moving.

9. AnimationLoop: Loop value of animation. if set to false, you can loop it by right mouse button.<br>
<br>

### DefaultAnims, ToolActionAnims and ToolIdleAnims
"DefaultAnims", "ToolActionAnims" and "ToolIdleAnims" Categories only need AnimationId or name of animation<br>
<br>

### EmoteWheelEmotes
To set emotes for Emote Wheel you need to type ButtonName and ScrollinFrameType without spaces like this:<br>
<img width="127" height="47" alt="image" src="https://github.com/user-attachments/assets/22c352aa-1e80-479b-9edd-fc8073b22fa4" /><br>
("R6" is ScrollingFrameType, "Wave" is ButtonName)<br>
<br>

### AdditionalData
This category has only 2 values available for now: "DefaultWalkSpeed" and "AnimationHandlerName". First one is a default speed of character in game you making SGA for. And second one is a name of Animation handler script in case if game uses other script for playing animations, so you can disable it later in options of my script You can use [Dex++](https://github.com/AZYsGithub/DexPlusPlus) to find this script (works only for script located in Character for now)

## Making your own file
<br>
When making your own file, remember:<br>
- Your file need to have GameId in it's name, after that you can type (almost) whatever you want (except for "-" sings, if i get it right). To get it, you can launch Emoter in game you want and go to Dev Console (F9) and find this string:<br>
<br>

`Game Id: 7623259179`<br>
or<br>
`"[SpecGameAnims Github]: Searching Anims file in Github for game 7623259179` (if you enabled "Show Debug Information" setting)<br>
<br>
"7623259179" is a GameId you need<br>
<br>
Recently to make creating file easier i made an update for AIDD (AnimationId Detector), named SaveToEmoter. Now you can use it to add animations!<br>
<br>
<img width="513" height="492" alt="image" src="https://github.com/user-attachments/assets/86cbd749-60b6-4482-89db-24ad3dbdae89" /><br>
<br>
To find out which part is responsible for what, you can just hover on it<br>
<img width="174" height="70" alt="image" src="https://github.com/user-attachments/assets/eee2dd7d-e01f-4548-9232-c044cee52e83" /><br>
<br>
With this function you don't need to add files and animations through files. It creates file with Id and game's name automatically!<br>
The only problem is the fact that it doesn't support CustomAnims.json file. You'll need to do everything for it manually.<br>
**Tip:** If you want to find and extract animations from character in some shop (for example), i could recommend you using [Dex++](https://github.com/AZYsGithub/DexPlusPlus), a powerful explorer script. With it you can find character you need and either type a path to it in AIDD GUI or just rename it to some special name so AIDD will be easier to find it. Just make sure not to brake the game while renaming 
<br>
### File loading priority
There are 4 files which are loading along with script. They are processing in this order:<br>
 1. AdditionalAnims file from Github (This file is loading animations i add for R15)
 2. CustomAnims.json file in your EmoterData folder
 3. SGA file from Github
 4. SGA file from your EmoterData/SpecificAnims folder<br>

(Loading of any of these files can be disabled in settings)<br>
It means that all animations from your local SGA file will rewrite animations and their types with same ButtonName, same with EmoteWheelEmotes<br>
## Comunication
After you make a file, you can always send it to [Discussions](https://github.com/Fixel656/Roblox-Emotes-GUI-Script-R6-R15/discussions/categories/your-sga-specific-game-animations) so i can add it to Github!