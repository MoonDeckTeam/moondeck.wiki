Also check MoonDeck Buddy's [wiki](https://github.com/FrogTheFrog/moondeck-buddy/wiki)!

## Black borders/Strange resolution/Strange scaling

This issue mostly haunts people using external displays.

Instead of a correctly scaled image like this:
![image](https://user-images.githubusercontent.com/22381748/217093410-400dfc6f-b9e5-475c-b591-c64f5e25d020.png)

You might end up with some black borders or otherwise cropped image:
![image](https://user-images.githubusercontent.com/22381748/217093472-5361290e-e594-4046-ac8f-a4bf1d69dca7.png)

So far, there are 2 known sources of this issue:

1. The external display is selected as a primary one. For some reason this can really mess with Gamescope if MoonDeck tries to pass custom resolution to Moonlight. Disabling the "pass to Moonlight" option in MoonDeck resolves this, but the other benefits are also gone. Unless Valve fixes this, the real solution is to have SteamDeck screen as primary display.
2. The Moonlight's display resolution used by Gamescope is set to anything other than Native (by default :/). It **must** be set to Native: 
![image](https://user-images.githubusercontent.com/22381748/217044316-3438fbac-09ce-47af-ae7a-3e9a125f7804.png)

## Failed to find application MoonDeckStream

Make sure the [Sunshine setup](https://github.com/FrogTheFrog/moondeck-buddy/wiki/Sunshine-setup) step has been completed.

If it still does not work, it could be one of the following:
* In some rare cases the app list is not synced between Sunshine and Moonlight. Manually verify that MoonDeckStream is in the app list, otherwise forget the host and add it again.
* If you have multiple host sharing very similar name where only difference is lower-case and upper-case letters, Moonlight might also select an incorrect one to start the stream with.
* You still have Nvidia Gamestream enabled and the Moonlight tries to connect it instead of Sunshine.

## Controller input is not working

This is a Sunshine or Moonlight issue. If migrating from Sunshine version <0.17, they recommend to do a complete reinstall. Otherwise try reinstalling `ViGEmBus` (on Windows) or asking on their Discord for support.

## Buddy appears offline/cannot be paired

### Make sure that Buddy server is up and running.

Enter the following on the host PC in a web browser (assuming that you did not change the port):
`https://localhost:59999/apiVersion`

You should see something along the lines of:
![image](https://github.com/FrogTheFrog/moondeck/assets/22381748/972c5274-4458-47cc-8180-ad4cc5888ea9)

This means that everything is OK **if** it is complaining about self signed certificate.

#### ERR_SSL_VERSION_OR_CIPHER_MISMATCH

If you're getting this error code instead, you need to downgrade the SSL protocol version to TLS 1.2 (see [SSL protocol](https://github.com/FrogTheFrog/moondeck-buddy/wiki/Configuration#ssl-protocol)). Don't forget to restart Buddy afterwards!

### Make sure that Buddy is not blocked by the firewall

Either add a firewall rule or make sure you have clicked "allow" when the Buddy was first launched.
Buddy should reachable on SteamDeck's web browser by entering `https://<host_ip>:<buddy_port>/apiVersion` (see section above on how the page should look like).


