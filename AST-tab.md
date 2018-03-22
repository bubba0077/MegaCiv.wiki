# Description
Almost every control you need for a game is found on the AST tab in the client. This tab shows the AST table much like on the physical version, with block filling in as AST advances, and also shows the census, cities, advancements, and current VP for each civilization. There are also a number of controls used to update the game state; we will go over each of these.
![AST Tab](images/AST_tab.png)

# Information
## AST
The AST area displays AST advancement by coloring in blocks as AST steps are achieved and showing the points earned. A ![Red X](images/x.png) designates the next AST step for which the requirements are not currently met. Mousing over any box brings up a tooltip that displays the age for that box and all of the requirements, along with whether they are met of not:
![AST Tooltip](images/AST_table_tooltip.png)

Clicking on the header of the first AST column will sort by <i>AST Position</i>.

## Pop(ulation)
This column displays how many citizens the civilization had at the last census.

Clicking on the header of this column will sort by <i>Population</i> (order modified by Military).

## Cities
This column displays how many cities the civilization had the last time it was updated.

Clicking on the header of this column will sort by <i>number of cities</i>.

## Adv(ancements)
This column displays the total number of technological advancements the civilization has. If you mouseover the value, a tooltip appears showing the breakdown between the tiers (1/3/6 VP).
![Advancement tooltip](Advanace_Tooltip.png)

Clicking on the header of this column has no effect.

## VP (Victory Points)
This column displays the total number of victory points the civilization currently has. If you mouseover the value, a tooltip appears showing the source of the points (AST/Advancements/Cities).
![VP tooltip](VP_Tooltip.png)

Clicking on the header of this column will sort by <i>victory points</i>.

## Turn
Displays the current turn number.

# Sorting the Table
The table can be sorted by clicking the header row on any of the columns listed below (descending order). Clicking an already sorted column will reverse the order between descending and ascending.
* Clicking the Civilization column will sort by AST (identical to how they are displayed on the AST table included in the game) [Phase 2]
![AST sorted by AST](AST_Sort.png)
* Clicking the Pop(ulation) column will sort by population. Sort descending for movement order. Civilizations with Military (allowed to move last) will automatically be sorted to the bottom. [Phase 3]
![AST sorted by Population (Descending)](Pop_Sort.png)
* Clicking the Cities tab sorts by number of cities. Sort descending for trade card acquisition order. [Phase 6]
![AST sorted by number of cities  (Ascending)](City_Sort.png)
* Clicking the VP column sorts by current victory points. Useful near the end to see who is "winning".
![AST sorted by victory points](VP_Sort.png)
* Clicking above the first column on the AST track sorts by AST-position. Sort descending for special ability order. [Phase 10]
![AST sorted by AST-position](AST_Position_Sort.png)

# Controls
## Take Census [End phase 2]
Creates a dialog to update civilization population.

## Update Cities [End phase 5 & 11]
Creates a dialog to update the number of cities.

## Advance AST [Phase 13]
Creates a dialog to confirm AST advancement and proceed to the next turn. <i>This cannot be undone.</i> Requirements for each civilization are shown, along with whether they meet each. In an expert game, there is also a checkbox to regress the civilization if they have no cities.

## Timer (Set/Reset/Run/Stop) [Phase 7]
Set and run the trade timer. The timer is synchronized between all clients. Timer will beep when 1 minute remains, 15 seconds remain, and each second from 5 to 1, with a series of beeps when time expires.
* Set: Set the length of the timer and reset
* Reset: Stop the timer if it is running and reset the time remaining
* Run: Start the timer counting down (shows when timer is stopped)
* Stop: Stop the timer but don't reset (shows when timer is running)

The same timer appears on the [Trade tab](Trade-Tab)

## Buy [Phase 12]
Opens the [purchase dialog](Buy-Dialog.md) for the civilization to purchase technologies. Once a civilization has submitted a purchase for this turn, their button will be inactive.

## Context Menu
Right-clicking on any civilization name opens up a context menu offering additional, lesser-used commands.
[Civilization context menu](Context_Menu.png)
### View
Switches active tab to this civilization's [information tab](Information-Tab) (opens the tab, if necessary).
### Edit
Opens up an [edit dialog](Edit-Dialog) for this civilization, allowing you to modify anything about the civilization.
### Regress
Regresses the civilization (reduces its AST advancement by one step). Mostly needed by the level-9 Regression calamity.
### Undo Purchase
Returns any technological advancements purchased by this civilization this turn and resets the "Buy" button so purchases can be remade.