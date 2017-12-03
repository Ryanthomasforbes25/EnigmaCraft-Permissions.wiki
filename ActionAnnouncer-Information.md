`<div class="updateContainer section">
<ol>
<li class="primaryContent messageSimple resourceUpdate" id="update-4314" data-author="clip">
<a href="members/clip.1001/" class="avatar Av1001m" data-avatarhtml="true"><img src="data/avatars/m/1/1001.jpg?1430279301" width="96" height="96" alt="clip"></a>
<article><blockquote class="ugc baseHtml messageText">
<div class="customResourceFields aboveInfo">
<dl class="customResourceFieldmc_versions">
<dt>Tested Minecraft Versions:</dt>
<dd><ul class="plainList"><li>1.8</li><li>1.9</li><li>1.10</li><li>1.11</li></ul></dd>
</dl>
</div>
<div style="text-align: center"><img src="//proxy.spigotmc.org/ac77e110b63d67550a238bacd0530b1fdd4cef94?url=http%3A%2F%2Fi.imgur.com%2FnXI7cCC.jpg" class="bbCodeImage LbImage" alt="[&#8203;IMG]" data-url="http://i.imgur.com/nXI7cCC.jpg" style=""> <br>
<img src="//proxy.spigotmc.org/4124f4fabdccfe615e3735b2449fbb770277cb66?url=http%3A%2F%2Fi.imgur.com%2Foghl8eP.png" class="bbCodeImage LbImage" alt="[&#8203;IMG]" data-url="http://i.imgur.com/oghl8eP.png" style=""><br>
<span style="font-family: 'Verdana'"><span style="color: #0059b3"><b><img src="//proxy.spigotmc.org/fc21d6353c633b3564112a4f1ce458bec16345e9?url=http%3A%2F%2Fi.imgur.com%2F9RdRN3P.gif" class="bbCodeImage LbImage" alt="[&#8203;IMG]" data-url="http://i.imgur.com/9RdRN3P.gif" style=""> </b><br>
<b>All in one action bar announcement plugin!</b><br>
See it live on <b>testplugins.com</b><br>
</span><br>
<span style="font-size: 26px"><span style="color: rgb(255, 0, 0)"><b>ONLY WORKS FOR LATEST</b><br>
<b>SPIGOT 1.8 or higher</b></span></span></span><br>
<br>
<br>
<img src="//proxy.spigotmc.org/ab9f9cdf1b0fe64b37684eefec6f7435c437de3b?url=http%3A%2F%2Fi.imgur.com%2FaEQVwTz.png" class="bbCodeImage LbImage" alt="[&#8203;IMG]" data-url="http://i.imgur.com/aEQVwTz.png" style=""><br>
<span style="font-family: 'Verdana'"><br>
<span style="color: #000000">Ordered/Random ActionBar announcements on set interval<br>
from config list!<br>
<br>
Announcements are editable in game by command!<br>
<br>
ActionBar announcement when players join the server!<br>
<br>
Send ActionBar announcement directly to players through commands!<br>
<br>
broadcast ActionBar announcements to all players online by command!<br>
<br>
API for other plugins/developers to send ActionBar announcements to a specific player/serverwide!<br>
<br>
By its self, ActionAnnouncer does not come with any placeholders to use in your messages aside from %player% and %online%.<br>
<br>
If you use my free add on plugin <a href="http://www.spigotmc.org/resources/clips-placeholderapi.6245/" class="internalLink">PlaceholderAPI</a>, you will have the ability to send 100s of placeholders from your favorite plugins through the actionbar by command or from your interval announcements!<br>
<br>
</span></span><br>
<img src="//proxy.spigotmc.org/52bc3b331cedcb266d8773344aaa8f2e18f28511?url=http%3A%2F%2Fi.imgur.com%2F20CX1WL.png" class="bbCodeImage LbImage" alt="[&#8203;IMG]" data-url="http://i.imgur.com/20CX1WL.png" style=""><br>
&#8203;</div><div style="text-align: left">
<div class="bbCodeBlock bbCodeCode">
<div class="type">Code (Text):</div>
<div class="code">&lt;command&gt;<br>
&lt;description&gt;<br>
&lt;permission&gt;<br>
<br>
/aa send &lt;player&gt; &lt;display time in seconds&gt; &lt;index/message&gt;<br>
send a player an ActionBar announcement<br>
actionannouncer.send<br>
<br>
/aa announce &lt;display time in seconds&gt; &lt;index/message&gt;<br>
send all players an ActionBar announcement<br>
actionannouncer.announce<br>
<br>
/aa reload<br>
reload the ActionBar config file<br>
actionannouncer.reload<br>
<br>
/aa start<br>
start interval announcements<br>
actionannouncer.start<br>
<br>
/aa stop<br>
stop interval announcements<br>
actionannouncer.stop<br>
<br>
/aa add &lt;message&gt;<br>
add an ActionBar auto announcement<br>
actionannounce.add<br>
<br>
/aa remove &lt;index&gt;<br>
remove an active ActionBar announcement by index<br>
actionannounce.remove<br>
<br>
/aa list<br>
list all active ActionBar announcements<br>
actionannounce.list<br>
<br>
/aa stfu || /aa quiet<br>
disable sounds when command based announcements are sent to you</div>
</div></div><div style="text-align: center"><img src="//proxy.spigotmc.org/801f7e9e6c4a9c55f7d0828aab61a3a0d2a139de?url=http%3A%2F%2Fi.imgur.com%2FQXDAOso.png" class="bbCodeImage LbImage" alt="[&#8203;IMG]" data-url="http://i.imgur.com/QXDAOso.png" style=""><br>
<br>
<span style="font-family: 'Verdana'"><a href="http://pastebin.com/fLMS2NRR" target="_blank" class="externalLink" rel="nofollow">View an explanation of the configuration here</a></span>&#8203;</div><a href="http://pastebin.com/fLMS2NRR" target="_blank" class="externalLink" rel="nofollow"> </a><br>
<div style="text-align: center"><br>
<img src="//proxy.spigotmc.org/44e820e62235dcc8644926fa5cb6493a014ffb40?url=http%3A%2F%2Fi.imgur.com%2F5XMfVBZ.png" class="bbCodeImage LbImage" alt="[&#8203;IMG]" data-url="http://i.imgur.com/5XMfVBZ.png" style="">&#8203;</div>
<div class="bbCodeBlock bbCodeCode">
<div class="type">Code (Text):</div>
<div class="code">//send an actionbar message to a specific player<br>
ActionAPI.sendPlayerAnnouncement(Player player, String message);<br>
<br>
//send an actionbar message to the whole server<br>
ActionAPI.sendServerAnnouncement(String message);<br>
<br>
//send an actionbar message to a specific player for a certain amount of time<br>
ActionAPI.sendTimedPlayerAnnouncement(Plugin plugin, Player player, String message, int seconds)</div>
</div><div style="text-align: center"><br>
<br>
<span style="font-family: 'Verdana'"><span style="font-size: 18px"><span style="color: #59b300"><b>If my plugins have made your server any better, feel free to donate to me below!</b><br>
</span></span><br>
<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&amp;hosted_button_id=T7GKCSM9NFDK4" target="_blank" class="externalLink" rel="nofollow"><img src="//proxy.spigotmc.org/9c91d77a0b024afc1d12d1caa95038bcb209d4b8?url=https%3A%2F%2Fwww.paypalobjects.com%2Fen_US%2Fi%2Fbtn%2Fbtn_donateCC_LG.gif" class="bbCodeImage LbImage" alt="[&#8203;IMG]" data-url="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif"></a><br>
</span><br>
&#8203;</div>
</blockquote></article>
<div class="messageMeta">
<span class="privateControls">
<a href="resources/actionannouncer.1320/report-update?resource_update_id=4314" class="OverlayTrigger item control report" data-cacheoverlay="false"><span></span>Report</a>
</span>
<span class="publicControls">
<a href="resources/actionannouncer.1320/like-update?resource_update_id=4314" class="item control LikeLink like" data-container="#likes-update-4314"><span></span><span class="LikeLabel">Like</span></a>
</span>
</div>
<div id="likes-update-4314">
<div class="likesSummary secondaryContent">
<span class="LikeText">
<a href="members/codeco.20894/" class="username" dir="auto">CodeCo</a>, <a href="members/zuan_shi.277736/" class="username" dir="auto">Zuan_Shi</a>, <a href="members/shuiqing2046.365853/" class="username" dir="auto">shuiqing2046</a> and <a href="resources/actionannouncer.1320/update-likes?resource_update_id=4314" class="OverlayTrigger">29 others</a> like this.
</span>
</div>
</div>
</li>
</ol>
</div>`