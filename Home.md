# Setup Guide
The mod uses two primary kind of detection methods, namely

1) Mod Id Channels
2) Translation Probing

## 1) Id Channels And General Banning
To ban a mod you can add it to the config like
```json
"bannedModIds": [
    "wurst-client",
    "meteor-client"
]

```
this can be also done by the in-game command: ```/idban ban id <ModID>```

and

unbanned by: ```/idban unban id <ModID>```

Now when a player joins if the mod can detect this name in the mod then they will be prevented from joining the server.

## 2) Translation Probing
Now many mods are not detectable by mod channels but here we can use translations in the mods to detect them, lets take the mod [Freecam Mod](https://github.com/hashalite/Freecam) for example. 

### 1) First we need to extract the mods lang files which we can do that by the following process
- rename the mod file like `freecam-fabric-1.3.6+mc1.21.11.jar` -> `freecam-fabric-1.3.6+mc1.21.11.zip`
- extract this zip file
- goto the extracted folder -> assets -> [modname] -> lang -> en_us.json (or any other lang file)
> NOTE: if the assets folder is missing then that mod is not detectable by Id Ban

### 2) Now that we have the translation keys for the mod we can pick one and configre Id Ban to detect that mod
- note down one translation key such as `key.category.freecam.freecam`
- add it to the mods config file
```json
"translationProbes": {
    "freecam": "key.category.freecam.freecam"
}
```
- this can also be done in-game using command: `/idban probe add freecam key.category.freecam.freecam`
> NOTE: This only allows the Id Ban to detect the mod, to enforce bannin you need to add it to the bannedModIds list

***

# Additional Information 
## 1) Whitelist Mod

The mod also supports whitelisting mods. So for examle there are multiple freecam mods to be detected and you want the mod 'legecy-freecam' to be allowd so then you can provide 'legecy-freecam' in  the modWhitelist so if the player is detected with that mod they will be allowd on the server. This feature is intended to be used with the Keyword Banning Feature

## 2) Keyword Mod Ban

Suppose there are multiple freecam mods, its not efficient to add every freecam mod in the banned mod list so insted we can just provide 'freecam'  in the bannedKeywords list to ban that mod.

## 3) Player Whitelist
If you want to allow some players to bypass mod checking then you can add them to the player whitelist like
```json
"playerWhitelist": [
    "DEAMJAVA"
  ]
```
Or by using in-game command: `/idban whitelist player add <Player Name>`
***
