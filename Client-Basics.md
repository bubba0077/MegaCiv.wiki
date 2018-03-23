# Setting Up to Run a Game
While the MegaCiv software is flexible, the recommended configuration is to have one "primary" client computer with at least two displays, one of which is a big-screen display located where everyone can see it during play. The primary computer will be used by the game coordinator to update status information (census, city count, etc.) and coordinate phases by displaying the order via sorting the AST. Additional computers primarily serve as additional locations for players to purchase technological advancements during the acquisition phase, and can also be used by players to inquire about game status (requirements, advancements owned, etc.).

Alternatively, you could have a big-screen display connected to a separate computer from the primary, but this would 

When you login for the first time on a computer, you will be asked to provide a user name. Currently this is used by the server log to explain which client sent which commands, but otherwise is of no importance.

# Managing Tabs
## New Tabs
One of each tab is created automatically whenever a new game is loaded, but you can create new tabs by clicking the ![Green Plus](images/green_plus.png) to the right of the other tabs. This will open a new tab dialog that will allow you to select the tab to create. "Add All" will add one of each tab that isn't already open in the current window.

## Moving Tabs
Tabs can be reorganized by dragging them to the desired position. All of the tabs in the client are also "tearable": they can be dragged out of the frame to create a new window. This is especially useful if you use two displays, such as on the recommended "primary computer". The primary computer would have two windows, one showing the AST tab maximized on the big-screen display that is resorted as necessary, and a second "working" window where the coordinator enters data. (Though this isn't necessary; any computer with a client could be connected to the big-screen.)

## Closing Tabs
Undesired tabs can be closed by right-clicking on the tab. This will give the option to either close the tab, or close all OTHER tabs.

If you close the last tab in a window or move it to another window, that window will close. If you close the last window, the client will exit. 

# Game Menu Commands
## Change User Name
You can change the user name associated with the client (the one you set the first time you run the client on a computer) by choosing "Change User Name" in the Game menu. The user name is used in the game and server log to identify which client sent each command, but otherwise has no effect.

## Load Defaults
This option, available in the Game menu, will restore the default size and position for all windows on the next restart. This will also remove the user name, so you will have to enter it again. Settings can also be reset by deleting the .net.bubbaland.megaciv.client.gui.settings file located in your home directory (%userprofile% on Windows, $HOME on *nix).

## Quit
Exits the client, no matter how many windows are currently open. All windows will be restored the next time the client runs.

## Others
Other Game menu commands are directly relevant for gameplay and are covered under [Running a Game](Running-a-Game).