Also check MoonDeck Buddy's [wiki](https://github.com/FrogTheFrog/moondeck-buddy/wiki)!

# Black borders/Strange resolution/Strange scaling

This issue mostly haunts people using external displays.

Instead of a correctly scaled stream like this:
![image](https://user-images.githubusercontent.com/22381748/217045547-400eac39-4fe0-4402-b7f3-f48cfd7f4f0f.png)

You might end up with some black borders or otherwise cropped image:
![image](https://user-images.githubusercontent.com/22381748/217044949-011c2ef5-da78-4c60-8a60-346d6db13204.png)

So far, there are 2 known sources of this issue:

1. The external display is selected as a primary one. For some reason this can really mess with Gamescope if MoonDeck tries to pass custom resolution to Moonlight. Disabling the "pass to Moonlight" option in MoonDeck resolves this, but the other benefits are also gone. Unless Valve fixes this, the real solution is to have SteamDeck screen as primary display.
2. The Moonlight's display resolution used by Gamescope is set to anything other than Native (by default :/). It **must** be set to Native: 
![image](https://user-images.githubusercontent.com/22381748/217044316-3438fbac-09ce-47af-ae7a-3e9a125f7804.png)
