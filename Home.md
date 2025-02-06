![](https://github.com/arrectis/retrobator-home/raw/refs/heads/main/smallCapsule.png)

Welcome to the Retrobator wiki!
This serves as the hub for Retrobator, a NES emulator available on [Steam](https://store.steampowered.com/app/3282220/Retrobator/) and [Itch.io](https://arrectis.itch.io/retrobator).

__To get the latest version of the AI mod, head to [Downloads](#Downloads).__

To report an issue, see [Issues](https://github.com/arrectis/retrobator-home/issues).
Also see [Discussions](https://github.com/arrectis/retrobator-home/discussions).

## What is Retrobator? ##
Retrobator is a nes emulator aiming to deliver a new kind of emulation experience.
I plan to achieve this by:
- Implementing rare or novel features.
- Integrating AI for interactivity and voice control.
- Providing extension points for modability.

## Features ##
- [Timeline](#timeline) - Use the Timeline slider to go back in time, watch again, or restart gameplay.
- [Map](#map) - Reveal traversed areas of the game by zooming out or by using a wide aspect ratio, with sprite replay for your entertainment.
- [Backgrounds](#backgrounds) - Replace in-game 'sky' pixels with custom and AI-generated* images, or make them fully transparent and overlay your game on a video, etc.
- [Butter Mode](#butter-mode) - Smooth background and sprite movement, especially during slow-motion replay.
- [AI Assistant Mod*](#ai-assistant) - Interact with your very own AI agent. 3rd-party AI account & credit required.
- Smooth and unmixed audio channel waveforms, with adjustable octaves for deeper bass.
- Fast-forward/rewind/slow-motion, input lag skip, CRT (old TV) filter, save states, and more.

### Timeline ###
The Timeline records your gameplay as you play, and allows you to seek backward through your gameplay as if you were navigating a YouTube video.  You may replay the action or even start over from any point in the timeline.

The timeline size is configurable, and consumes around 50MB of disk space per hour.

### Map ###

As you play, Retrobator will attempt to stitch together a 'map' of all of the areas you've been to in the game.

Using a mouse wheel or gamepad sticks, you can zoom out and pan around in any direction to see previous game areas.
Map will also be shown in the empty border regions of the window surrounding the game's display area.

#### Sprite Replays ####
The map also shows replays of recent sprite activity that occurred on those sections of the map.  The frequency and duration of these replay loops is configurable in the _Map_ menu.

_Note: Sprite activity history does not persist across game sessions, currently._

### Backgrounds ###
For any given game, you can insert custom background images into various sections of the game. Do this from within the _Backgrounds_ menu.

When you add a background image, Retrobator will attempt to replace the game's blank background tiles/pixels with that of your own image, giving the game a high-resolution background scenery.

_Note: While this technique works well for some games / game areas, you will often see the image bleed through in-game tiles when it should not.
One solution is to label the problematic game tiles (using the [Tile Labels](#tile-labels) menu) and flag them as 'opaque'. Note that labels are also exportable.

Additionally, when you add a background image, Retrobator will remember the general graphical makeup of the current game screen, and will apply the background image whenever it detects the same area of the game in the future.

### Butter Mode ###
This feature smooths out background scrolling and sprite motion between game frames by interpolating game tiles between frames.

This feature is very pronounced at slow-motion speed (hold down the slow-motion key or lightly press gamepad triggers).

At normal gameplay speed (usually 60hz) this effect will only be noticeable on displays with a higher refresh rate than 60hz.

### Tile Labels ###
Game graphics are composed of squares of pixels called 'tiles'.  Together, these tiles form things like enemies, items, characters, scenery, etc.

Using Retrobator, you can highlight, group, and label tiles that you see on the current game screen. This has several uses:
- Labels are shown on-screen (when paused) and also provided to the AI Assistant for contextual awareness when an event occurs.
- Tiles can be marked 'Disable Custom Backgrounds', so that custom backgrounds will not show through them at all.
- Tiles can be marked 'Force Custom Backgrounds', so that custom backgrounds will completely cover them.

Tile labelling may support additional features in the future.

#### Labelling Tiles ####
- Open a game.
- While playing, find some graphics you want to label.
- Select 'Tile Labels' in the main menu.
- Using a mouse, highlight a thing you want to label, which may be composed of multiple tiles.
- Right-click on the highlighted thing to create a 'tile group' for it.
- Optionally label the tile group with the name of the thing (duplicate names are allowed) or set other properties.

### AI Assistant ###
This is an __optional__, __experimental__ feature that is provided as a downloadable mod, and __requires OpenAI API credit to use.__

Alternate AI providers may be available in the future.

What you can do with the AI assistant:
- Ask your AI assistant (via voice or text) to do various things for you: Open games, enable cheats, generate backgrounds, etc. 
- Converse, banter, and have your assistant react to in-game [events](#event-labels).
- Give your AI a custom personality.

Note: This feature uses OpenAI's _Advanced Voice Mode_, which is currently in 'Preview'.  This means that:
- This feature may break without notice. Check this page for updates to the OpenAI mod that may address these changes.
- The number of verbal exchanges you can have may be capped per-day, depending on the model configured.

The assistant's intelligence and capabilities are likely to evolve as AI models evolve and capacity is ramped up over the coming months and years.

#### Enabling the AI Assistant ####
First, you must install the latest supplemental package found in the [Downloads](#downloads) section, which contains the AI capability.

_Why isn't this feature bundled with Retrobator, you ask?  Some app stores mandate that 3rd-party, paid services be funneled through the store's subscriptions or microtransactions systems.  As this would increase the cost of these services to you, I've opted to release this feature as an open-source mod instead._

Next, you must create an OpenAI API key:
1. Create an OpenAI API developer platform account on their site (Currently [platform.openai.com](https://platform.openai.com)). 
2. Add some _Pay as you go_ credit. (Currently in the settings under _Billing_)
3. In the _Dashboard_, create an API key, and copy it to the clipboard.

Finally, in Retrobator, open the OpenAI menu, and paste the key into the 'key' field.
From this point, you should be able to chat with the AI assistant by holding a push-to-talk button ('tab' key, or left shoulder gamepad button), or by typing into the 'Chat' field in the _AI Assistant_ menu.  

The _AI Assistant_ menu has more options for configuring your AI assistant's personality and reactiveness to events.

_Note: Retrobator may also provide application state and recent event information alongside your message to the AI assistant.__

### Event Labels ###
Retrobator does not send video of your gameplay session to the AI assistant. So one might ask: How does it know what's happening? 

The answer: Via labelled 'events'. Example events:
- 'Game opened' (predefined)
- 'Player died'
- 'Game over'
- 'Finished stage'

etc.

To label an event, you must provide examples of the event to Retrobator in order to "teach" it how to identify them.

The general procedure is as follows:
- Load up a game.
- Play it for a while; long enough for multiple instances of the particular event to occur.
- Open up the 'Event Labels' window.
- Mark __all__ occurrences of the event that are in the current timeline.  For each occurrence, you must provide a frame number before and frame number after the occurrence.
- Press the 'Discover Event' button to create the event. If successful, you can then label the event as you see fit.

_Note: Event labels are also exportable. Labels for some games have been provided in the [supplement package](#downloads)._

## Importing And Exporting ##

Many things can be exported from Retrobator:
- Custom backgrounds
- Tile labels and event labels
- Mods (AI providers, etc.)

An exported _package_ takes the form of a .zip file or .png file (with embedded data), and may contain any/all of the items listed above.

To import or export a package, go to the _Import/Export_ menu and select the appropriate tab to get started.

## About Mods ##
Mods are simply C# code files that are compiled and cached at runtime that interact with Retrobator.
Before enabling any mods, be sure to inspect the code and confirm that they are safe to use.

_Note: The mod API is evolving, and is not yet documented._

## Q&A ##

### Who is behind this? ###
A single highly-motivated insane man.

### What are the supported platforms? ###
Windows is the only officially supported platform at the moment, with others tentatively planned.

### What games are supported? ###
Although most games are compatible with Retrobator, a few notable games are not at this time.  If you want a particular game to be supported, let me know [here](https://github.com/arrectis/retrobator-home/issues).

### Where do I find games to use with Retrobator? ###
Retrobator requires NES games in digital file form (typically called 'ROMs'). You can find indie NES games in digital form on [Itch.io](www.itch.io). 

When it comes to classic NES games, I can't help you there. Personally, I've used INLRetro and RetroBlaster hardware to create digital backups of games that I physically own, which is how I source my ROMs.

### What's next? ###
I've got a couple upcoming features planned, as well as a long tail of other ones I'm thinking about (demand permitting).

If there is feature you'd like to see happen, drop it in [Discussions](https://github.com/arrectis/retrobator-home/discussions).

## Downloads ##
(Check here periodically for updates.)

![](https://github.com/arrectis/retrobator-home/raw/refs/heads/main/Supplemental%20Package%20v1.2.png)

To install, download the PNG file above and import from within Retrobator.
You can also download the mod in ZIP form [here](https://github.com/arrectis/retrobator-home/raw/refs/heads/main/Supplemental%20Package%20v1.2.zip).

Games with labelled events:
```games with events:
Bad Dudes
Blade Buster
Blaster Master
Contra
Crystalis
Base Wars
Dragon Warrior
Duck Hunt
Faxanadu
Final Fantasy
Flea!2
Ironsword
Kid Icarus
Legacy of the Wizard
The Legend of Zelda
Marble Madness
Mega Man 2
Metroid
Mike Tyson's Punch-out
Pinball
Pinky
Pinky Xmas
Sam's Journey
Startropics
Super Mario Bros
Super Mario Bros 2
Super Mario Bros 3
Tecmo Bowl
Tetris
Turtle Rescue
Zanac
Zelda II
```