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
* [MegaCiv_Server.jar](MegaCiv_Server.jar)<br/>
  Needed only on the computer that will serve on server.
* [MegaCiv_Client.jnlp](MegaCiv_Client.jnlp)<br/>
  Needed only if using the [web server method](Setting-up-a-MegaCiv-Server#server-with-multiple-clients-with-web-server), and then only on the web server.
* [MegaCiv_Client.jar](MegaCiv_Client.jar)<br/>
  If using a web server, only needed on the web server. Otherwise, needed on all computers that will serve as clients.
