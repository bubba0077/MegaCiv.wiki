# Overview
[MegaCiv](https://boardgamegeek.com/boardgame/184424/mega-civilization) is an epic civilization building game, but coordinating a game that can play up to 18 people can be a chore, and calculating technology costs with multiple possible discounts is difficult and error-prone. Both of these make an already long game even longer and reduce overall enjoyment. This software, when combined with one or more computers and a large-screen monitor or television, streamlines game management and lets you put the focus back on the fun stuff: building and trading your way to a superior civilization!

This software tracks pertinent data in your MegaCiv game, and when combined with a large-screen monitor, displays it where everyone can see it. Data can be sorted by several different aspects (e.g., AST, population, cities) to display order-of-play during each phase of the game. An automated advancement purchasing system allows players to quickly try several different combinations of technologies and know the correct cost each time. A built-in timer allows you to set a limit on trade sessions to keep the game moving.

Using this program, you will no longer need the census track, AST chart, or credit chits.

# Requirements
* 1 or more computers with [Java 8+](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* LAN and/or Internet capability [if using multiple computers]
* Large (32"+) monitor/television connected as a display to one computer [Recommended]
* [Web server](Setting-up-a-MegaCiv-Server#Server-with-multiple-clients-with-web-server) [Optional]

# Description
This software uses a server/client model, with a server coordinating and one or more clients connecting to display and interact with the game data. The software uses Java, which (theoretically) allows it to be platform-independent (Win/Mac/Linux). There are three files in the release, two required and one optional:
* [MegaCiv-Server.jar](https://github.com/bubba0077/MegaCiv/releases/latest/MegaCiv-Server.jar)<br/>
  Needed only on the computer that will server on server.
* [MegaCiv-Client.jar](https://github.com/bubba0077/MegaCiv/releases/latest/MegaCiv-Client.jar)<br/>
  If using a web server, only needed on the web server. Otherwise, needed on all computers that will serve as clients.
* [MegaCiv-Client.jnlp](https://github.com/bubba0077/MegaCiv/releases/latest/MegaCiv-Client.jnlp)<br/>
  Needed only if using the [web server method](Setting-up-a-MegaCiv-Server#server-with-multiple-clients-with-web-server), and then only on the web server.

While the GUI is highly functional for the most part, it's basic looking and isn't fully scalable. My Java training is nearly 20 years old and never included much emphasis on GUI design. I've brought myself up to speed on most modern Java aspects, but I still have trouble effectively using layout managers. If anyone with better Java GUI skills than I wants to contribute, I'd be grateful.

# Licenses
Except as restricted by the original rights holders, all original software here is released under the [GNU GPL 3.0](https://www.gnu.org/licenses/gpl-3.0.en.html). Anyone who makes improvements is encouraged to contribute back to this project via a pull request.

Glassfish included under [CDDL 1.1 and GPL 2.0](https://javaee.github.io/glassfish/LICENSE)<br/>
Apache Commons, Jackson API, and Google Guava included under [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0)<br/>
Tyrus project included under [CDDL 1.1](https://github.com/tyrus-project/tyrus/blob/master/LICENSE.txt)<br/>
JSoup included under [MIT license](https://jsoup.org/license)<br/>
JFreeChart included under [GPL 2.1](http://www.jfree.org/lgpl.php)<br/>
Audio files provided by Mike Koenig under [CC Attribution License 3.0](https://creativecommons.org/licenses/by/3.0/us/)<br/>