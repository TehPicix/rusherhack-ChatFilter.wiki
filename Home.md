This plugin creates a file in your rusherhack folder, (`.minecraft/rusherhack/config/chatfilter/filter.txt`) which is used to match against messages and filter spam/advertising

An example of the filter file is defined below, as this file is empty by default:
```properties
# Any discord link with the following vanity URLs
((discord)?\.?gg(\/.|\/)|discord\.com\/invite\/).*(shop|spawnmason|melonmen|donfuer|pitfight|2b2tkits|spawnbuilders|ncts).*

# Any message containing the following words, and a discord link
(kit|gear|free|prices|pay|rusher|communist|giveaway|rocket\sgroup|buy|stuck|equip|okra|shop|delivery|stock).*((discord)?\.?gg|tinyurl.com|shorturl.at|noxshop|lichess.org|rusher)

# Any message that contains the following domains
donfuer.com|2b2t.shop|2b.shop|magshop2b2t|omada.cafe|azura.lol|buymeacoffee.com|shop2b2t.com|rusherhack.org|dupemart.store|freshtools.store|2p2t.org

# Any message starting with a spam word
^<[A-Za-z0-9_]{3,16}>\s*>?\s*(ass|piii|kek|egg|erm|meow|mrow|dih|mreow|lel|la+g|be+p|bab|(j(o|\*|0)+b))

# Any message that contains only a single character
^<[A-Za-z0-9_]{3,16}>\s*>?\s*(.{1})$

# Any message that is only a number with 3 digits
^<[A-Za-z0-9_]{3,16}>\s*>?\s*([0-9]{3})$

# Random Fact bots
^<[A-Za-z0-9_]{3,16}>\s*>?\s*fact\s\#[0-9]*

# Melon men niggas
^<[A-Za-z0-9_]{3,16}>\s*>?\s*(me.*l(o|a|e)*n(.*(men|le+m|lons|on))?)$

# Hydra spam
^<[A-Za-z0-9_]{3,16}>\s*>?\s*(refund\shydra|hydra\sshop|buy\sfrom\shydra)
```