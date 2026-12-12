# Documentation & Tutorial

## SGA (Specific Game Animations) and how it works
Before stepping in all this, i would recommend you to check these:<br>

[AnimationTrack documentation](https://create.roblox.com/docs/reference/engine/classes/AnimationTrack)<br>
[Running foreign animations problem](https://devforum.roblox.com/t/running-foreign-animations-in-my-game/3404809)<br>
[Dex++ - The Freedom Explorer](https://github.com/AZYsGithub/DexPlusPlus)
<br><br>
All data can be stored in:<br>

- Files in SpecificGameAnimations folder in my Github repository
- Files in [Workspace folder of your executor]/EmoterData/SpecificAnims
- CustomAnims.json file in (Workspace folder of your executor)/EmoterData<br>
- AdditionalAnims file in my Github repository

  Each file in these folders (except for CustomAnims.json and AdditionalAnims files) made for each game and NECESSARILY need to have an GameId of a game in name of file you need (except for CustomAnims.json file, it was made for animations playable on ANY game an you need to made this file yourself) and formated as JSON.<br><br>

### File loading priority
There are 4 files which are loading along with script. They are processing in this order:<br>
 1. AdditionalAnims file from Github (This file is loading animations i add for R15)
 2. CustomAnims.json file in your EmoterData folder
 3. SGA file from Github
 4. SGA file from your EmoterData/SpecificAnims folder<br>

(Loading any of these files can be disabled in settings)<br>
It means that all animations from your local SGA file will rewrite animations and their types with same ButtonName, same with EmoteWheelEmotes<br><br>

  There are 5 categories in file:
  - "CustomEmotes": Category with Animations you can play
  - "CustomBundles": Category with groups of Movement animations
  - "DefaultAnims": Category with default anims for each game (like run, walk, fall, etc.) made for options like Stop Default Anims. Kinda useless for now as i didn't make a function to disable custom Animate scripts maded by developers of their game yet<br>
  (By the way "Animate" is a (mostly) local script that handles character's animation on running, jumping and other moves. In some places developers may make their own Animate scripts and call them other names, like Nullscape or Blade Ball).
  - "ToolActionAnims": White list of animations that will be always played even if you playing an emote. Made mostly for animations where you act with tool or attacking with/without it (You can turn it off in settings).
  - "ToolIdleAnims": Another white list of animations that will be always played even if you playing an emote. Made mostly for animations whe you just holding tool (You can turn it off in settings as well).
  - "EmoteWheelEmotes": Category with emotes you want to set for your emote wheel.<br>
  - "AdditionalData": Category with additional options and values
<br>
Also, "EmoteWheelEmotes" Category in CustomAnims.json file is separated by two other Categories: "R6EmoteWheelEmotes" and "R15EmoteWheelEmotes". First one is for R6 rig and second one is for R15.<br>
<br>
All data in files looks like this:
    
```json
{
	"CustomEmotes": [
	["Dance1", "Dance 1", "Spec", 1, 180435571, 0.1, 1, "PriorLow", true],
	["Emote2", "Emote 2", "Spec", 1, 13772468608, 0, 2, "PriorHigh", false]
	],
	"CustomBundles": [
		[
		["Bundle1", "Bundle 1", "Spec"],
		["Run", "Run", "136336776520965", 0.19, 1, "PriorLowRunning8", true],
		["Walk", "Walk", "124771611518572", 0.19, 1, "PriorLowRunningUntil8", true],
		["Idle", "Idle", "10921071918", 0.19, 1, "PriorLowIdle", true]
		],
		[
		["Bundle2", "Bundle Test", "Spec"],
		["Run", "Run", "136336776520965", 0.19, 1, "PriorLowRunning8", true],
		["Walk", "Walk", "124771611518572", 0.19, 1, "PriorLowRunningUntil8", true],
		["Idle", "Idle", ["10921071918", "10921072875"], 0.19, 1, "PriorLowIdle", true]
		]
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
		"DefaultWalkSpeed": 24, "AnimationHandlerName": "Animator", "Version": 1
	}
}
```

Let's look at each category.<br>
<br>

### CustomEmotes
Each Emote in this category looks like this:<br>
<img width="1025" height="99" alt="NoName" src="https://github.com/user-attachments/assets/72daf536-23ef-4341-9927-5e047917ddd4" /><br>

1. ButtonName: Name of button in GUI. Needed for EmoteWheel and other functions (Highly reccomended to have special name to avoid errors)<br>

2. ButtonText: Text shown on Button in GUI.<br>

3. ScrollingFrameType: Type of ScrollingFrame on which the button will be located: R6, R15, or Spec (Specific). R6 and R15 ScrollingFrames are frames with default emotes or emotes playable on ALL games. Not recommended for SGA, better use it for CustomAnims.json file. 
Spec is Scrolling frame made specially for SGA <br>

4. LayoutOrder: Layout Order of GUI, Group of Emotes in which animation will be located (1 - Dances, 2 - Actions, 3 - Walk&Run, 4 - Poses&Idles, 5 - Other, 6 - Attack) <br>

5. AnimationId: Id of animation you want to add. Make sure it's published in roblox avatar marketplace or made by creator of the game you making this file for. [More info](https://devforum.roblox.com/t/running-foreign-animations-in-my-game/3404809);<br>

6. FadeTime: Fade time of animation (if set to 0, animation will start playing instantly)<br>

7. AnimationSpeed: Speed of animation<br>

8. AnimationType: Type of animation. It's actually kinda complicated, because words in it works like tags.<br>
- Priority: "PriorLow" sets priority to Action3, "PriorHigh" sets priority to Action4. If you don't know what that means, go to [Roblox documentation](https://create.roblox.com/docs/reference/engine/classes/AnimationTrack)<br>
- Pause: If you type "Pause" word in string, it will automatically pause in the TimePosition of seconds you type right after "Pause" word (Default is 1), whick is useful for some animations (Used in DeathRagdoll for R15 and Scared for R6 as example). Animations of this type is marked by yekkow color of UIStroke when playing<br>
- Running: This type with "Running" word makes animation play when your character is running and stops when it standing. Also, the speed of animation is equivalent to your character's speed (in settings you always can disable stopping animation when character is jumping/falling or climbing).<br>
This tag also has subtags:
   - Minimum WalkSpeed: The number you type right after "Running" word is a minimum WalkSpeed required for animation to play (very helpful when you add Sprint animations)
   - Maximum WalkSpeed (Until): The number you type right after "Until" word is a maximum WalkSpeed required for animation to play
   - "OnJump": This subtag is made so running animation won't stop if you jump
- Idle: This type makes the opposite: animation is playing when standing and stops when moving.

9. AnimationLoop: Loop value of animation. if set to false, you can loop it by right mouse button.<br>
<br>

### CustomBundles
In this category each Bundle is an array containing other arrays:<br>
- First array MUST contain bundle's data: BundleName, BundleText and type of rig this bindle made for:
1. BundleName: Name of bundle which will be used in EmoteWheel and other functions
2. BundleText: "Decorational" name of bundle
3. RigType: "R6", "R15" and "Spec". "Spec" one is universal type made for SGA
- Every other arrays are containing animations<br>

Animations stored here are similiar to CustomAnims, but still their structure is a bit changed:<br>
<img width="1038" height="71" alt="image" src="https://github.com/user-attachments/assets/12f7e223-8ccf-432f-8f5f-80d48d82b50c" /><br><br>

1. ButtonName: Same as in CustomAnims
2. ButtonText: Same as in CustomAnims
3. AnimId: Same as in CustomAnims, BUT also has new option for Idle type: if your idle animation has ALT animation (Animation that playing with 1/10 chance), instead of "AnimId" you must type ["AnimId", "AltAnimId"]
4. FadeTime: This thing only works for "Idle" and "Running" types. This is made to prevent visual bugs. **Recommendation:** For R6 RigType FadeTime is 0.1, and for R15 is 0.2 (or 0.19)
5. AnimationSpeed: Same as in CustomAnims
6. AnimationType: Same as in CustomAnims, but with more tags: 
- Priority tag lost some purpose here, but may be needed later. Still required
- There is no "Pause" tag
- Added more movement types: "Jumping", "Falling", "Swimming", "SwimIdle" and "Climbing" with some subtags:
   - "Running" type has the same subtags as in CustomAnims
   - "Jumping" type has deprecated subtag "NoFall": it made for bundles without falling animation. With it animation won't stop after 0.3 seconds
7. AnimationLoop state: Lost it's purpose here as any animations here must be looped. May be needed in future.

### DefaultAnims, ToolActionAnims and ToolIdleAnims
"DefaultAnims", "ToolActionAnims" and "ToolIdleAnims" Categories only need AnimationId or name of animation<br>
<br>

### EmoteWheelEmotes
To set emotes for Emote Wheel you need to type ButtonName and ScrollinFrameType without spaces like this:<br>
<img width="370" height="72" alt="image" src="https://github.com/user-attachments/assets/f26e4bdd-f4c8-43ee-892d-58fd044b62c1" /><br>
(Emote1 is a position of button on which you set animation, "R6" is ScrollingFrameType, "Wave" is ButtonName)<br>

If you want to set animation from bundle or the whole bundle, type this:<br>
For animation: "Bundle[BundleName][AnimName]"<br>
For whole bundle: "Bundle[BundleName]All"<br>
<br>

### AdditionalData
This category has 3 values available for now: "DefaultWalkSpeed", "AnimationHandlerName" and "Version". 
- "DefaultWalkSpeed" is a default WalkSpeed of character in game you making SGA for
- "AnimationHandlerName" is a name of Animation handler script in case if game uses other script for playing animations, so you can disable it later in options in Emoter (works only for script located in Character for now)
- "Version" is a value for version of file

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
If you want to make files easier, i made an update for AIDD (AnimationId Detector), named SaveToEmoter. Now you can use it to add animations!<br>
<br>
<img width="513" height="492" alt="image" src="https://github.com/user-attachments/assets/86cbd749-60b6-4482-89db-24ad3dbdae89" /><br>
<img width="491" height="295" alt="image" src="https://github.com/user-attachments/assets/09d69ef7-e375-488f-9f79-295de61ae368" />

<br>
To find out which part is responsible for what, you can just hover on it<br>
<img width="174" height="70" alt="image" src="https://github.com/user-attachments/assets/eee2dd7d-e01f-4548-9232-c044cee52e83" /><br>
<br>
With this function you don't need to add files and animations through files. It creates file with Id and game's name automatically!<br>
The only problem is the fact that it doesn't support CustomAnims.json file. You'll need to do everything for it manually.<br><br>

**Tip:** If you want to find and extract animations from character in some shop (for example), i could recommend you using [Dex++](https://github.com/AZYsGithub/DexPlusPlus), a powerful explorer script. With it you can find character you need and either type a path to it in AIDD GUI or just rename it to some special name so AIDD will be easier to find it. Just make sure not to brake the game while renaming 
<br>

## Comunication
After you make a file, you can always send it to [Discussions](https://github.com/Fixel656/Roblox-Emotes-GUI-Script-R6-R15/discussions/categories/your-sga-specific-game-animations) so i can add it to Github!