![](https://proxy.spigotmc.org/4124f4fabdccfe615e3735b2449fbb770277cb66?url=http%3A%2F%2Fi.imgur.com%2Foghl8eP.png)

All in one action bar announcement plugin!
See it live on testplugins.com

ONLY WORKS FOR LATEST
SPIGOT 1.8 or higher


![](https://proxy.spigotmc.org/ab9f9cdf1b0fe64b37684eefec6f7435c437de3b?url=http%3A%2F%2Fi.imgur.com%2FaEQVwTz.png)

Ordered/Random ActionBar announcements on set interval
from config list!

Announcements are editable in game by command!

ActionBar announcement when players join the server!

Send ActionBar announcement directly to players through commands!

broadcast ActionBar announcements to all players online by command!

API for other plugins/developers to send ActionBar announcements to a specific player/serverwide!

By its self, ActionAnnouncer does not come with any placeholders to use in your messages aside from %player% and %online%.

If you use my free add on plugin PlaceholderAPI, you will have the ability to send 100s of placeholders from your favorite plugins through the actionbar by command or from your interval announcements!



![](https://proxy.spigotmc.org/52bc3b331cedcb266d8773344aaa8f2e18f28511?url=http%3A%2F%2Fi.imgur.com%2F20CX1WL.png)

> <command>
> <description>
> <permission>

> /aa send <player> <display time in seconds> <index/message>
> send a player an ActionBar announcement
> actionannouncer.send

> /aa announce <display time in seconds> <index/message>
> send all players an ActionBar announcement
> actionannouncer.announce

> /aa reload
> reload the ActionBar config file
> actionannouncer.reload

> /aa start
> start interval announcements
> actionannouncer.start

> /aa stop
> stop interval announcements
> actionannouncer.stop

> /aa add <message>
> add an ActionBar auto announcement
> actionannounce.add

> /aa remove <index>
> remove an active ActionBar announcement by index
> actionannounce.remove

> /aa list
> list all active ActionBar announcements
> actionannounce.list

> /aa stfu || /aa quiet
> disable sounds when command based announcements are sent to you

![](https://proxy.spigotmc.org/801f7e9e6c4a9c55f7d0828aab61a3a0d2a139de?url=http%3A%2F%2Fi.imgur.com%2FQXDAOso.png)

[View Config.yml](http://pastebin.com/fLMS2NRR)

![](https://proxy.spigotmc.org/44e820e62235dcc8644926fa5cb6493a014ffb40?url=http%3A%2F%2Fi.imgur.com%2F5XMfVBZ.png)

> //send an actionbar message to a specific player
> ActionAPI.sendPlayerAnnouncement(Player player, String message);

> //send an actionbar message to the whole server
> ActionAPI.sendServerAnnouncement(String message);

> //send an actionbar message to a specific player for a certain amount of time
> ActionAPI.sendTimedPlayerAnnouncement(Plugin plugin, Player player, String message, int seconds)

If my plugins have made your server any better, feel free to donate to me below!
[Donate](https://www.paypal.me/FoxMGamingMods)