![](https://github.com/arrectis/retrobator-home/raw/refs/heads/main/smallCapsule.png)

Welcome to the retrobator wiki!

This serves as the hub for Retrobator, a NES emulator available on [Steam](https://store.steampowered.com/app/3282220/Retrobator/) and [Itch.io](https://arrectis.itch.io/retrobator).

To get the latest version of the AI mod, head to [Downloads](#Downloads).

To report an issue, see [Issues](https://github.com/arrectis/retrobator-home/issues).
Also see [Discussions](https://github.com/arrectis/retrobator-home/discussions).

## What is Retrobator? ##
Retrobator is a nes emulator aiming to deliver a new experience.
I plan to achieve this by:
- Implementing rare or novel features.
- Integrating AI for interactivity and voice control.
- Providing a platform for the community to build upon.

### Who is behind this? ###
A single highly-motivated insane man.

### What are the supported platforms? ###
Windows is the only officially supported platform at the moment, with others tentatively planned.  If you have a particular platform in mind, let me know [here](https://github.com/arrectis/retrobator-home/issues).

### What games are supported? ###
Although most games are compatible with Retrobator, a few notable games are not at this time.  If you want a particular game to be supported, let me know [here](https://github.com/arrectis/retrobator-home/issues).

### Where do I find games to use with Retrobator? ###
Retrobator requires NES games in digital file form (typically called 'ROMs'). You can find indie NES games in digital form on [Itch.io](www.itch.io). 

When it comes to classic NES games, I can't help you there. Personally, I've used INLRetro and RetroBlaster hardware to create digital backups of games that I physically own, which is how I source my ROMs.

## Features ##

- [Timeline](#timeline) - Use the Timeline slider to go back in time, watch again, or restart gameplay.
- [Map](#map) - Reveal traversed areas of the game by zooming out or by using a wide aspect ratio, with sprite replay for your entertainment.
- [Backgrounds](#backgrounds) - Replace in-game 'sky' pixels with custom and AI-generated* images.
- [Butter Mode](#butter-mode) - Smooths-out background and sprite movement, especially during slow-motion replay.
- [AI Assistant*](#ai-assistant) - Interact with your very own AI agent. 3rd-party AI account & credit required.
- Smooth and unmixed audio channel waveforms, with adjustable octaves for deeper bass.
- Fast-forward/rewind/slow-motion, input lag skip, CRT (old TV) mode, save states and more.

### Timeline ###
The Timeline records your gameplay as you play, and allows you to seek backward through your gameplay as if you were navigating a YouTube video.  You may replay the action or even start over from any point in the timeline.  _Note: Once you restart from a previous point, future gameplay history is lost._

The timeline length is configurable, and currently consumes around 50MB of disk space per hour.

### Map ###

As you play, Retrobator will attempt to stitch together a 'map' of all of the areas you've been to in the game.  Essentially, this is just a bunch of visual snapshots of old game screens that surround your current game screen.

_Note: This feature is quite janky, and will soon undergo a rewrite. See the corresponding issue [here](https://github.com/arrectis/retrobator-home/issues/9)._

#### Viewing The Map ####
Using a mouse wheel or gamepad sticks, you can zoom out from your current position, and pan around in any direction.  Pressing a game button will return you to your current game on the map.
If you are using a wide aspect ratio (configurable in the settings), you will also see bits of the map to your left or right.

#### Sprite Replays ####
The map also shows replays of recent sprite (character) activity that occurred on those sections of the map.  The frequency and duration of these replay loops is configurable in the _Map_ menu.

### Backgrounds ###
For any given game, you can insert custom background images into various sections of the game. Do this from within the _Backgrounds_ menu.

When you add a background image, Retrobator will attempt to replace the game's blank background tiles (and other tiles that contain background pixels) with your image, giving the game a sort of static, high-resolution background scenery.

_Note: While this technique works well for some games / game areas, it is very prone to error; you will often see the custom background bleed through game tiles where it should not.
The simple (if tedious) solution is to highlight the problematic game tiles (using the [Tile Labels](#tile-labels) menu) and flag them as 'opaque'._

_Note: You can also download tile labels that were created by others if they are available. See [here](#importing-and-exporting) for more information._

#### Per-Scene Backgrounds ####
When you add a background image, Retrobator will remember the general graphical makeup of the current game screen, and will apply the background image whenever it detects the same area of the game.  This detection threshold is adjustable.

(TODO: Explain the Backgrounds menu in detail.)

### Butter Mode ###
This feature smooths out background scrolling and sprite motion between game frames.

As most games operate at a fairly high frame rate (~60fps) during normal game play, this will only be noticeable on displays with a higher refresh rate.
It is, however, very noticeable during slow-motion (hold down the slow-motion key or lightly press gamepad triggers).

_Note: Improvements to this algorithm are [in the works](https://github.com/arrectis/retrobator-home/issues/11)_

### Tile Labels ###
Graphics are made up of squares of pixels called 'tiles'.  Together, these tiles form things like enemies, items, characters, scenery, etc.

Using Retrobator, you can highlight, group, and label tiles that you see on the current game screen, allowing Retrobator to identify what things are on the screen during the game.

Uses for labelled tile (groups) include:
- Displays labelled names on-screen (when paused.)
- Allows you to mark tiles as 'opaque', so that custom backgrounds will not bleed through them.
- Provides the AI assistant with knowledge of what is showing on screen when an event occurs or when communication is sent.

#### Labelling Tiles ####
- Open a game.
- While playing, find some graphics you want to label.
- Select 'Tile Labels' in the main menu.
- Using a mouse, highlight a thing you want to label, which may be composed of multiple tiles.
- Right-click on the highlighted thing to create a 'tile group' for it.
- Optionally label the tile group with the name of it (duplicate names are allowed) or set other options.

### AI Assistant ###
This is an __optional__, __experimental__ feature that is provided as a downloadable mod, and __requires OpenAI API credit to use.__

Alternate AI providers may be available in the future.

What you can do with the AI assistant:
- Ask your AI assistant (via voice or text) to do various things for you: Open games, load cheats, generate backgrounds, etc. 
- Converse, banter, and have your assistant react to in-game [events](#event-labels).
- Give your AI a custom personality.

Note: This feature uses OpenAI's _Advanced Voice Mode_, which is currently in 'Preview'.  This means that:
- This feature may break without notice. Check this page for updates to the OpenAI mod that may address these changes.
- The number of verbal exchanges you can have may be limited to some amount per-day.
- AI services like this are likely to get smarter and cheaper in the coming months and years. 

#### Enabling the AI Assistant ####
First, you must install the latest supplemental package found in the [Downloads](#downloads) section.  

_Why isn't this feature bundled with Retrobator, you ask?  Steam requires that any 3rd-party paid services be funneled through Steams subscriptions or microtransactions systems.  As this would increase the cost of these services to you, I've opted to release this feature as an open-source mod instead._

Next, you must create an OpenAI API key:
1. Create an OpenAI API developer platform account on their site (Currently [platform.openai.com](https://platform.openai.com)). 
2. Add some _Pay as you go_ credit. (Currently in the settings under _Billing_)
3. In the _Dashboard_, create an API key, and copy it to the clipboard.

Finally, in Retrobator, open the OpenAI API menu window, and paste the key into the 'key' field.

From this point, you should be able to chat with the AI assistant by holding a push-to-talk button ('tab' key, or left shoulder gamepad button), or by typing into the 'Chat' field in the _AI Assistant_ menu.  The _AI Assistant_ menu has more options for configuring your AI assistant. 

_Note: Retrobator will include basic application state in its messages to the AI provider alongside your messages to the AI assistant._

_Note: Some models may not return voice, only text._

### Event Labels ###
Retrobator does not send video of your gameplay session to the AI assistant. So one might ask: How does it know what's happening? 

The answer: You must label some events. Example events:
- 'Game opened' (predefined)
- 'Player died'
- 'Game over'
- 'Finished stage'

etc.

To label an event, you must provide examples of the event to Retrobator in order to "teach" it how to identify them. This creates a labelled event.

The general procedure is as follows:
- Load up a game.
- Play it for a while; long enough for multiple instances of the particular event to occur.
- Open up the 'Event Labels' window.
- Mark __all__ occurrences of the event happening in the timeline. This means marking a frame before and frame after each example event in the timeline.
- Press the 'Discover Event' button to create the event. If successful, you can then label the event as you see fit.

_Note: You can also import event labels that others have already created and exported. Event labels for some games have been provided in the [supplement package](#downloads)._

## Importing And Exporting ##

Many things can be exported from Retrobator:
- Custom backgrounds
- Tile labels and event labels
- Mods (AI providers, etc.)

An exported _package_ takes the form of a .zip file or .png file (with embedded data), and may contain any/all of the above things.  See the [supplemental package](#downloads) as an example.

To import or export a package, go to the _Mods_ menu and select the appropriate tab to get started.

## About Mods ##
Mods are simply C# code files that are compiled and cached at runtime that interact with Retrobator.
Before enabling any mods, be sure to inspect the code and confirm that they are safe to use.

_Note: The mod API is evolving, and is not yet documented._

## Downloads ##
(Check here periodically for updates.)

![](https://github.com/arrectis/retrobator-home/raw/refs/heads/main/Supplemental%20Package.png)

To install, download the PNG file above and import from within Retrobator.
You can also download the mod in ZIP form [here](https://github.com/arrectis/retrobator-home/raw/refs/heads/main/Supplemental%20Package.zip).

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
Kid Icarus
Legacy of the Wizard
The Legend of Zelda
Marble Madness
Mega Man 2
Metroid
Mike Tyson's Punch-out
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