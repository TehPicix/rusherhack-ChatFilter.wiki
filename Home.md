This plugin creates a file in your rusherhack folder, (`.minecraft/rusherhack/config/chatfilter/filter.txt`) which is used to match against messages and filter spam/advertising

An example of the filter file is defined below, as this file is empty by default:
```properties
# Any discord link with the following vanity URLs
(discord)?\.?gg(\/.|\/).*(shop|spawnmason|melonmen|donfuer|pitfight|2b2tkits|spawnbuilders).*

# Any message containing the following words, and a discord link
(kit|gear|free|prices|pay|rusher|communist|giveaway|rocket\sgroup|buy|stuck|equip|okra).*((discord)?\.?gg|tinyurl\.com|shorturl.at|noxshop)

# Any message that contains the following domains
donfuer.com|2b2t.shop|2b.shop|magshop2b2t|omada.cafe|azura.lol|buymeacoffee.com|shop2b2t.com

# Any message starting with a spam word
^<[A-Za-z0-9_]{3,16}>\s*>?\s*(ass|piii|kek|egg|erm|meow|mrow|la+g|be+p|(j(o|\*|0)+b))

# Any message that contains only a single character
^<[A-Za-z0-9_]{3,16}>\s*>?\s*(.{1})$
```