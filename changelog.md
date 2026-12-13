# v1.1.22

* Added a few missing sprites

# v1.1.21

* Added sprites for the 12 Demons of Christmas
* Colored skill icons for 12DoC participants

# v1.1.20

* Fixed several visual bugs

# v1.1.19

* Fixed a very specific crash on LevelInfoLayer

# v1.1.18

* Bumped to Geode on 2.209
* Added Showcase Buttons
* Improved Visuals of Recommended Levels
* Fixed a few minor bugs

# v1.1.17

* Fixed another visual bug

# v1.1.16

* Fixed a visual bug

# v1.1.15

* Bumped Geode Version
* Patched up potential crash spots

# v1.1.14

* Fixed "Progress to Max Level" calculations in the XP Menu

# v1.1.13

* FINALLY fixed a long-running bug where completed levels would sometimes not be marked as completed

# v1.1.12

* Skills are no longer forced to be at least Level 1
* Reverted XP Menu fix
* Removed Grandpa Demon as an incompatibility
	* It shouldn't crash with Grandpa Demon installed, but I cannot guarantee that for sure

# v1.1.11

* Added Level Pinning to Packs
* Fixed XP Menu having incorrect total progress percentages
	* Previously acted as if you were a level *above* your current level, since the mod starts every skill at Level 1

# v1.1.10

* Fixed a bug where Recommendations didn't update
* Added a "Page" System for Monthly Packs, to separate them by Year
	* The old tab can be Toggled in settings
* Added a setting to highlight the Tier you're working on
	* Also added a setting for "Highlight Latest Monthly Pack"
* Added a "Pin" button to Packs that pins them at the top of the list
* Added a notification icon to the Monthly Tab for when new packs get released

Other Notes:
* Added Grandpa Demon as an incompatibility, due to it messing with vanilla nodes that GDDP depends on, causing crashes
	* It is also no longer officially supported and not on the Geode index
	* I will not be attempting to re-add compatibility

# v1.1.9

* Fixed lag spikes upon level completion (for real this time)
* GDDP level complete now checks for Testmode and Ignore Damage too

# v1.1.8

* (Hopefully) Fixed freezing upon level completion (for GDDP Levels)
* Fixed text overflow when the Recommended menu has no levels
* Fixed progress bar not appearing sometimes on the level lists
* Fixed trailing comma on levels recommended for 3+ Skills

# v1.1.7

* Fixed a crash in the Stats Menu when having a Plus Medal without a Normal Medal
* Fixed Plus Medal display being wrong

# v1.1.6

* Attempted to fix various freezing bugs (Search Popup, Level Complete, etc.)
* Added a missing Monthly Pack Completion milestone in the Stats Popup
* Ranks and Medals now have an accurate percentage when looking at their info in the Stats Menu
* Fixed a typo in the Random Level Selector popup

# v1.1.5

* Attempted to fix a weird crash from Level Cells
* Added some more Options to Reset Stats (in case someone gets them as a bug)
	* Reset Ranks
	* Reset Achievements
* Added the "Unlock If Progressed" Option to the Bypass Category
	* Any pack that you have progress on will automatically be unlocked, regardless of rank status

# v1.1.4

* Fixed Major FPS Drops, sorry about that

# v1.1.3

* Fixed some internal issues
* Fixed an issue with the mod's save data
* Bumped Geode version to v5.5.3

# v1.1.2

* HOPEFULLY fixed the bug where levels are marked as completed when they aren't
* Fixed a bug where the game would instantly crash on startup

# v1.1.1

* (Hopefully) Finally fixed a bug where levels would be mistakenly marked as completed

# v1.1.0

Major Additions/Changes:
* Cleaned up codebase by A LOT
* Reworked Recommendations system to match the website
* Added a Button next to Recommended Levels to tell you what Skill they were Recommended for (Can be Disabled)
* Merged Skillsets and most hardcoded data to the Main List
* You can now view your Projected XP Value on an Uncompleted Level
* Added a Random Level Selector in Packs
	* Completed & Uncompleted Filters
	* Customizable Weight & Offset for more fine-tuned results
* Progress Bars on Packs and Recommendations now Automatically Update
* Added Achievement Popups for Packs and Medals (Can be Disabled/Customized)
* Improved Stats Menu UI and made it update Dynamically
* Added Fancy Medals (And an Option to Toggle Them)

Minor Additions/Changes:
* XP now shows your progress to the Max Level for a Skill
* XP now displays the Correct Progress to your Next Level
* Check/Uncheck All no longer scrolls the menu back to the top
* Highest/Next Highest now show the actual Highest/Next Highest you have or don't have/skipped in Stats
* Fixed Roulette Name Entry being cleared on Check All/Uncheck All
* Removed "Reduce Demon Label Effects" as it didn't do much to help anyway
	* Alternative option is to disable "Fancy Demon Labels"
* Patched up some crashes thanks to Jasmine
* Fixed some unaligned UI on mobile devices

# v1.0.16

* Fixed Roulette not working

# v1.0.15

* Fixed monthly timer desync
* Changed my implementation of stoi (safe_stoi) to Geode's
* Removed Grandpa Demon compatibility
* Roulette now uses bit flags instead of whatever I was doing previously
* Changed Z Order of tabs for Touch Priority purposes
* Fixed positioning of The Temple Series' icons

# v1.0.14

* Updated for Geode v5 & GD v2.2081
* Any GDDP Level can have a startpos now
* Attempted to fix a weird crash involving top levels
* Hopefully finally fixed Gauntlet Mode on the Roulette 

Known Issues:
* Monthly Timer Desyncs

# v1.0.13

* Moved Practice copies to their respective levels instead of one big menu
* Fixed a bug with the Roulette and added an autosave to it
* Added Text Effects and Sprites for the 12 Demons of Christmas (2025)
* Updated Bonus Packs section in the Stats menu so it doesn't overflow

# v1.0.12

* Fixed a crash involving **square.png** AGAIN, this time in the Bonus Tab

# v1.0.11

* Fixed a crash involving **square.png** that crashed people who didn't have Texture Loader/Texture Packs loaded
(How does this even happen???)

# v1.0.10

* Titles have been renamed to Medals
* Added Fancy Text for Pack Names, Level Names, and Demon Labels
* Medals now have extra info on their progress
* Demon Labels are now text-based instead of sprite-based
	* This means all sprites with Small Text and Large Text will be unused, though will stay in the mod for compatibility reasons
* Added an option to soft reset your completed levels in the mod under "Refresh Stats"
	* This will not mess with ranks and is only here for accidental completions/bugs. If you want to reset ranks, you will need to delete the mod's save data and reinstall.

* Minor Bug Fixes
	* Fixed levels in the Roulette advancing at the wrong percentage in "Gauntlet" mode
	* Fixed having a level of -1 on a skill with no XP
	* Practice Packs will now ACTUALLY trim placeholder IDs, as it wasn't previously for some reason 


# v1.0.9

* Ported to MacOS
* Bumped Geode Version

# v1.0.8

* Added Sprites for Pearl Tier
* Fixed Onyx & Amethyst Sprite Alignment
* Added "EXTREME" Plus Title
* Lowered "GRANDMASTER" Title Requirement

# v1.0.7

* Ported to iOS
* List Layer now trims out placeholder IDs so it doesn't mess with results
* The game will no longer crash when inputting non-numbers in number inputs
* You will no longer keep your rank progress but will still keep your rank
	* Removed this feature because people thought it was a bug

# v1.0.6

* Readded Practice Packs since they can now be actively maintained

# v1.0.5

* Fixed levels being moved to Legacy still having XP
* Fixed link in support popup

**Thank you all for 500K Downloads <3**

# v1.0.4

* Updated my username and all references to my old username
* Added Unique Placeholder Pack Sprite
* Added Sprites for some Special Skillset Badges
* Fixed a visual bug involving the "Titles" section of the Stats menu

# v1.0.3

* Fixed levels being marked as completed when they weren't

# v1.0.2

* Attempted to fix a weird mobile crash
* Added some options relating to the side buttons of the GDDP Menu
* Added an option to disable the monthly timer
* Added Descriptions for each Setting Section
* Fixed Aspect Ratio and Z Ordering Issues

# v1.0.1

* Added sprite for 12 Demons of Christmas (2024)

# v1.0.0

This is now the definitive version of the mod. It took me over 8 months to program, and several years for the mod to come into fruition, but it's finally done. I'd like to thank everyone, especially the GDDP Staff, who supported me along the way. More updates will come eventually. Thanks for playing. <3
~ Mocha

* Renamed the mod (GDDP Integration -> GDDP - Demon Progression)
* Added the Roulette Menu
	* Select Packs to use in it
	* Can be Random Seed or Set Seed
	* Extra Challenge Modes included
	* Export and share your Saves and Settings with friends
* Removed Practice Packs and Rate All Demons
	* Practice Packs are too hard to maintain, all startpos levels have to be official, so when new levels get added/replaced, it gets confusing
	* Rate All Demons isn't very useful or necessary now, with the introduction of mods like "Fake Rate" and "Demons in Between"
* Various Bugfixes
	* Futureproofed some stuff
	* Fixed some crashes
	* Searching should be faster
	* Minor XP Speed Improvements
* Quality of Life Improvements
	* The Mod will now try to get completed GDDP Levels from your save file
	* Packs will now detect whether or not levels were completed outside that respective pack
	* Recommendations now check for new ones on refreshing the menu
	* Added time until next Monthly Pack

# v1.0.0-beta.47

* Reorganized Settings
* Updated for GD 2.207 & Geode 4.0
* Added a new setting that moves skillset badges on the Level Info page
* Added a new setting that lets you hide Bonus levels outside of GDDP Menus 

# v1.0.0-beta.46

* Optimized the Recommendations and XP System a bit
* Futureproofed the Recommendations and XP System
* Fixed a minor detail I missed with the Swing XP update, whoopsies!
* Added a new option that lets you hide Monthly levels outside of GDDP Menus
* Tweaked text in the Ranks section of Stats
* Added Compact Lists compatibility (kinda)
* Fixed Current Monthly BG Extending past where it was supposed to
* Monthly Packs now have the Red Progress Bar before Partial Completion
* Monthly Packs now have a subtle background color based on year
	* Can be turned off in settings
* Updated for Geode 3.9
* Tweaked settings a bit

# v1.0.0-beta.45

* Added the Search Menu
	* Includes Filters for difficulties, packs, skillsets, and XP.
	* Sort Results by Pack, Difficulty, Name, or Age (and reverse results as well)
* Fixed some bugs
	* Fixed a bug with Recommendations
	* Fixed a visual bug with skillset badges

Known Issues:
* Rate All Demons is still broken, don't know when I'll fix it :v
* Saved levels sometimes crashes, try going into the GDDP Menu to refresh data and see if that fixes it

# v1.0.0-beta.44

* Fixed a crash
	* Recommendations now always refresh XP to prevent this from happening

# v1.0.0-beta.43

* Fixed Recommendations not recognizing Swing XP
* Ported settings to the new system
* Recommendations now start generating upon beating a level in the GDDP
* Fixed a visual bug involving Stats

# v1.0.0-beta.42

* Added Swing as a new Skill XP
* Removed News since it's kinda useless

# v1.0.0-beta.41

* Fixed a crash involving exiting lists before levels load
* Tried patching up a few crash spots

# v1.0.0-beta.40

* Fixed a major crash and fixed cache not caching due to an oversight

Known Issues:
* Visual bug involving Rate All Demons
	* Literally no clue why it's happening, please help

# v1.0.0-beta.39

* Added the Recommendations Menu
	* Works roughly similar to how the website does it
	* Expect bugs, this is still in beta
	* Recommended Levels have a special appearance (can be disabled)
* Fixed some crashes
* Added an option to lower the Demon XP button
* Lessened the amount of annoying popups
* Fixed some Sprite Alignments

# v1.0.0-beta.38

* Added a Skill XP System based on the one in the GDDP Website
	* You can view all your XP progress on the main GDDP Menu
	* GDDP Levels now have an XP button on the Level Info page
	* While the Max Levels don't match the website, the Level Scaling does.

# v1.0.0-beta.37

* Added a support button
	* Also added a setting to disable it
* Added news
* Fixed a weird crash

# v1.0.0-beta.36

* Fixed Titles not showing correctly
* Having a rank without having the requirements overwrites percent progress for Titles

# v1.0.0-beta.35

* Fixed Rate All Demons
	* Spreadsheet Parsing Code borrowed from hiimjustin
* Still investigating mobile crashes

# v1.0.0-beta.34

* Fixed Various Visual Bugs
	* Rate All Demons is broken due to API Changes, will fix later.
* GDDP Checks no longer apply to Weekly or Gauntlet Levels

# v1.0.0-beta.33

* Fixed a crash

# v1.0.0-beta.32

* Added more crash checks
* (Hopefully) fixed mobile crashes
* Rank progress in the Stats Menu are now clamped

# v1.0.0-beta.31

* Added JSON Validation checks to prevent crashes.
* Depreciated "listID", "practiceID", and "totalLevels"
* You will maintain your progress to a rank even if a level is moved to Legacy
	* Note that this does not apply for Plus Ranks.

# v1.0.0-beta.30

* Attempted to fix crashes (again)

# v1.0.0-beta.29

* The mod now tells you to refresh your data if it's outdated and won't crash on saved levels

# v1.0.0-beta.28

* Attempted to fix some mobile crashes
* Fixed Titles having incorrect requirements
* Fixed a bug involving Your Plus Title in the Stats menu

# v1.0.0-beta.27

* Redid database systems
	* Does not use in game lists anymore (significantly faster & easier to update)
	* Comments are now disabled on packs
	* Any previous saves will be automatically converted
	* Obtaining levels in a pack is much easier
	* Total Levels is now counted dynamically instead of being a number on the database
* Added ADEPT Title
* Various bugfixes
	* Fixed crash when viewing stats with Obsidian or Obsidian+
	* Fixed progress not registering
	* Hopefully fixed crashes related to entering packs

# v1.0.0-beta.26

* Fixed Settings Page Crash (again)

# v1.0.0-beta.25

* Added missing nullptr checks (Thanks Alphalaneous!)

# v1.0.0-beta.24

* Fixed a weirdly specific crash
* Converted Stats Menu tabs to ButtonSprites instead of whatever I did
* Pages API Compatibility
* Fixed some sprite alignment issues
* Fixed Settings Page crash
* Attempted to fix save file bugs
* ABSOLUTE PERFECTION now shows the correct percentage

# v1.0.0-beta.23

* Fixed Crash
* Fixed a few Graphical Errors

# v1.0.0-beta.22

* Ported to 2.206
	* Fixed a visual bug with progress bars
	* Ported web requests to the new system
* Added the Stats Menu
* Partially Completed/Completed Monthly Packs now have Epic Fire

# v1.0.0-beta.21

* Added Progress Bars
	* Progress Bar colors in the Lists now match the ones in the menus
* Added as many Node IDs to the GDDP Stuff as I could
* Patched up Beta 20 stuff
	* Insane/Extreme Demon ratings now rely on GDDL Tiers as opposed to 3 seperate APIs
* Fixed Main Menu related issues (I think)

# v1.0.0-beta.20

* Added skillset badges
* Added failsafes for missing textures
* Fixed coin icons in LevelBrowserLayer causing visual bugs
	* This also sets an ID for the Grandpa Demon face, let me know if this conflicts with another mod
* Added an option to enable GDDP Ratings for all difficulties **\([Made by wint0r](https://github.com/wint0r), tweaked by Me\)**
	* Uses IDS, NLW, and Pointercrate API
* Added some more options
* Fixed Disable Grandpa Demon Effects (I think)

# v1.0.0-beta.19

* Fixed save bugs
	* Main packs no longer get rid of ranks if the pack is completed
	* Monthly packs no longer are completed at 0/6
* Fixed Legacy Lock Label

# v1.0.0-beta.18

* Completely Overhauled the save system
	* Save data is now tied to List IDs rather than the ID of the pack in an array
		* This means packs that are added/removed will no longer affect previous data like it once did
		* This is also a simpler method and allows save data to be built off of easier since each value now uses the same structure
	* Saved values are now a proper JSON as opposed to a bunch of arrays
	* Old save data will be unused in favor of the new system
* Monthly Packs now have a "+" suffix if partially completed
* Changed string formatting since I was doing it in a stupid way before

# v1.0.0-beta.17

* Data Caching is now disabled by default, can be enabled in settings
* Updated the "Custom Difficulty Faces" description to not include misinformation (i forgot to update it)
* Packs can now be inserted into any position instead of just beginning/end
* Custom Difficulty Faces can now be enabled outside of the GDDP Menus

# v1.0.0-beta.16

* Attempted to patch out all Save File bugs
* Fixed things crashing in super specific cases
	* Fixed crash when no packs are in a list
	* Fixed custom sprites not functioning with DP_Invisible
* Months are now Color Coded
* Added a Support Button where you can donate to my Ko-Fi c:
* Changed the way new Bonus Pack additions function
* Modified the Lock text to say what rank you need (will not show further ranks)

# v1.0.0-beta.15

* Changed Menu Icon to look more like a regular GD Menu Icon
* Fixed Practice Packs (again)
* Fixed Practice Packs not showing GDDP Graphics
* Added "(Practice)" suffix

# V1.0.0-beta.14

* Main & Legacy Practice Packs are separated now
* Fixed Practice Packs overwriting progress
* Made a very tiny adjustment to the Map Pack replacement button

Side Note:
* Yes, I know nobody has access to Practice Packs yet but I'm doing stuff in preparation.

# v1.0.0-beta.13

* Fixed crash related to level lists
* New config option to replace Map Packs
	* Prioritizes Compact Menu Button over this option

# v1.0.0-beta.12

* Fixed Visual Bug involving Levels in Bonus and Monthly Packs
* Non-GDDP Lists don't get visuals applied to them anymore

# v1.0.0-beta.11

* Prevented Crashes related to fetching pack data
* Added Pack Descriptions
* Difficulty Faces are now collected individually instead of being based on the current pack
	* Fixes incorrect difficulties
	* Fixes difficulties showing on Non-GDDP levels
	* Allows for Bonus Packs and Monthly Packs to show difficulties
	* Not all levels will have the individual difficulties at the start, please be patient with me
* Mod no longer accesses depreciated database values
* Progress evaluation should be significantly better
* Fixed a minor bug where the mod wouldn't detect you as outside of the GDDP menus

Known Issues:
* Due to the way the Grandpa Demon compatibility works currently, when using Disable Effects...
	* Projected Stars particles may be hidden
	* Some effects may not be hidden on some levels

# v1.0.0-beta.10

* Fixed Custom Difficulty Faces in Legacy Packs
* Modified Practice Pack Implementation (will be available later)

# v1.0.0-beta.9

* Added Custom Difficulty Faces (finally)
	* Only applied to Main/Legacy Levels (for now)
	* Grandpa Demon Support w/ Included Config Options
* Heavily Optimized Textures
* Added Setting Sections
* Added Compact Menu Button

# v1.0.0-beta.8

* Fixed Compatibility Issues (thanks SpaghettDev for your help)

# v1.0.0-beta.7

**This mod is now an official part of the GDDP. Thank you for your support! <3**

* Main Pack Completions now show the Plus Sprite like they should've been
* Legacy Packs are now locked behind Main Ranks (can be toggled off)
* Better Progress Evaluation (might fix mobile crashes)
* Rewrote the "plus" name display (Demons + -> + Demons)
* Fixed the Loading Circle showing up on the Creator Menu instead of the GDDP Menu
* Modified the Custom List Menu

# v1.0.0-beta.6

* Added Practice Versions of the Main Tiers. (Will be available later)
* Added a "+" next to tiers you have the rank for.
* Completed Packs now use a Gold Font
* Added Triple Spikes /\\/\\/\\ <3
* Added Mod Tags

# v1.0.0-beta.5

* Fixed Progression not letting you advance even though you have the required levels

# v1.0.0-beta.4

* Fixed Mobile UI
* Added a new Bonus Pack
* Fixed List Disappearing after exiting a Level

# v1.0.0-beta.3

* Added Bonus & Monthly Packs (Will Be Available Later)
* Modified Level Lists and Level Info for GDDP Packs/Levels
* Added Progress Tracking
* Added more config options
* Custom Difficulty Faces will be added in the future when it's compatible with Grandpa Demon

**Thank you guys for 7K Downloads <3**

# v1.0.0-beta.2

* Added Legacy Packs
* Added an Alternate Menu Button (Can be toggled in the settings)
* Made Pack Data Fetching Asynchronous
* Optimized Mod Textures

# v1.0.0-beta.1

* New, more reliable system for getting Lists
* Changed the BG color of the GDDP Menus

# v1.0.0-alpha.1

* Initial Release, adds a new button to the Creator Menu with all Main GDDP Lists.