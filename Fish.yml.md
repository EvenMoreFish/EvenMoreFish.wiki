- Work in progress -

(27th Dec 2021, 21:33 GMT)

## The file
This is the file for creating, modifying or deleting fish: if you're running the server locally or viewing the files on MultiCraft through FTP/SFTP, you can use a text-editor such as [Notepad++](https://notepad-plus-plus.org/). At some point in the very distant future I plan to add in a way of modifying this file using a web-editor like LuckPerms uses, but right now (and probably for quite a while) it's just the basic text editor.

## Creating fish
Fish are the most customisable feature of this plugin, which is a good job considering this is a fishing plugin! This does however mean that there's so many values its almost a skill within itself to add fish in. Hence why this wiki exists, if you intend to regularly add fish to your server I recommend the `CTRL + B` hotkey to bookmark this page to your browser. If you need any help at any point, feel free to send a message in #help-chat in [the discord help server](https://discord.gg/Hb9cj3tNbb) for further support.

***

    fish:
This is the main section for adding, modifying or deleting fish: this bit should contain a list of rarities that then have a list of fish for that rarity, looking something along the lines of this:

![A stock example of the fish: category in fish.yml](https://media.discordapp.net/attachments/723194663519125618/925118988579668018/unknown.png)

If you would like a default fish (using just the COD) material, putting `Fish: ""` will have the plugin generate a default fish for you - you may wish to use this feature if you're adding in lots of common fish and don't want to have to specify the material, size or lore: each of which can be modified independently to create a unique variety of fish for your server.

***

### The Fish Themselves
#### Info
The options for fish will follow as a long list, alphabetically sorted for ease of finding however you can use `CTRL + F` to search for keywords in this wiki page. None of these options are required (apart from a few which depend upon each other), so you can mix and match to create your ideal fish!

#### The Settings
`allowed-regions:`

This setting **requires** that you have either RedProtect or WorldGuard installed on your server, this specifies the regions which the fish can only be found in - if the player is in no region or a region not specified in the allowed-regions value, the plugin either choose a different fish or no fish at all: you are able to specify more than one region

![The allowed-regions option in the config.](https://media.discordapp.net/attachments/723194663519125618/925130501512122468/unknown.png)

`biomes:`

Similar to the _allowed-regions_ value, this limits which biomes the fish can be found in, and is formatted exactly the same as a list of 1 or more biomes, if the player isn't in one of these mentioned biomes they won't be able to catch this fish.

`glowing: `

This adds a useless enchantment to the fish (unbreaking 1) and hides this enchantment from the player, so it just appears to be glowing for them. This will not be compatible with any future release that allows you to add enchantments to the fish due to the fact it hides the enchantments.

In this photo, the first fish is non-glowing (`glowing: false`) and the second is glowing (`glowing: true`).

![An image comparing a glowing fish with a non-glowing fish.](https://media.discordapp.net/attachments/723194663519125618/925138365114908723/unknown.png)

`permission:`

This is a permission node required for players to fish this fish, note that you **must have Vault installed** to be able to use this feature. You also need to ensure that players have at least one fish in this rarity that they will have permission to catch otherwise the plugin won't be able to give the player any fish.

`weight:`

When adding this, it is **imperative** you apply it to all fish in this fish's rarity - otherwise this will be the only fish to appear and it'll be pointless. A higher value of weight means the fish is more likely to appear and a lower value means it's less likely to appear, the total sum of all the fish's weights in the rarity does **not** have to add up to 100, it can be any number at all. (I did try to find a webpage but none were very relevant to what was needed)