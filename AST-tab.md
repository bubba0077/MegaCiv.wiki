# Description
Almost every control you need for a game is found on the AST tab in the client. This tab shows the AST table much like on the physical version, with block filling in as AST advances, and also shows the census, cities, advancements, and current VP for each civilization. There are also a number of controls used to update the game state; we will go over each of these.
![AST Tab](images/AST_Tab.png)

# Information
## AST
The AST area displays AST advancement by coloring in blocks as AST steps are achieved and showing the points earned. A ![Red X](images/x.png) designates the next AST step for which the requirements are not currently met. Mousing over any box brings up a tooltip that displays the age for that box and all of the requirements, along with whether they are met of not:
![AST Tooltip](images/AST_Table_Tooltip.png)

Clicking on the header of the first AST column will sort by <i>AST Position</i>.

## Pop(ulation)
This column displays how many citizens the civilization had at the last census.

Clicking on the header of this column will sort by <i>Population</i> (order modified by Military).

## Cities
This column displays how many cities the civilization had the last time it was updated.

Clicking on the header of this column will sort by <i>number of cities</i>.

## Adv(ancements)
This column displays the total number of technological advancements the civilization has. If you mouseover the value, a tooltip appears showing the breakdown between the tiers (1/3/6 VP).<br/>
![Advancement tooltip](images/Advance_Tooltip.png)

Clicking on the header of this column has no effect.

## VP (Victory Points)
This column displays the total number of victory points the civilization currently has. If you mouseover the value, a tooltip appears showing the source of the points (AST/Advancements/Cities).<br/>
![VP tooltip](images/VP_Tooltip.png)

Clicking on the header of this column will sort by <i>victory points</i>.

## Turn
Displays the current turn number.

# Sorting the Table
The table can be sorted by clicking the header row on most of the columns (descending order). Clicking an already sorted column will toggle the order between descending and ascending. The column and direction of the sort is indicated by a colored triangle. 
## Sort by AST [Phase 2 (Descending)] (default)
Click the header of the "Civilization (Player)" column
## Sort by Population [Phase 3 (Descending)]
Click the header of the "Pop" column. Civilizations with Military (allowed to move last) will automatically be sorted to the bottom.
![AST sorted by Population (Descending)](images/Pop_Sort.png)
## Sort by Number of Cities [Phase 6 (Ascending)]
Click the header of the "Cities" column.
![AST sorted by number of cities  (Ascending)](images/City_Sort.png)
## Sort by Victory Points
Click the header of the "VP" column. Useful near the end to see who is "winning".
![AST sorted by victory points](images/VP_Sort.png)
## Sort by AST-Position [Phase 10 (Descending)]
Click the header of the first column on the AST track.
![AST sorted by AST-position](images/AST_Position_Sort.png)

# Controls
![AST with controls numbered](images/AST_Controls.png)
## Take Census (1) [End phase 2]
Creates a dialog to update civilization population.
## Update Cities (2) [End phase 5 & 11]
Creates a dialog to update the number of cities.
## Advance AST (3) [Phase 13]
Creates a dialog to confirm AST advancement and proceed to the next turn. <i>This cannot be undone.</i> Requirements for each civilization are shown, along with whether they meet each. In an expert game, there is also a checkbox to regress the civilization if they have no cities.
## Timer (Set/Reset/Run/Stop) (4) [Phase 7]
Set and run the trade timer. The timer is synchronized between all clients. Timer will beep when 1 minute remains, 15 seconds remain, and each second from 5 to 1, with a series of beeps when time expires.
* Set: Set the length of the timer and reset
* Reset: Stop the timer if it is running and reset the time remaining
* Run: Start the timer counting down (shows when timer is stopped)
* Stop: Stop the timer but don't reset (shows when timer is running)
The same timer appears on the [Trade tab](Trade-Tab)
## Buy (5) [Phase 12]
Opens the [purchase dialog](Buy-Dialog.md) for the civilization to purchase technologies. Once a civilization has submitted a purchase for this turn, their button will be inactive.
## Context Menu (6)
Right-clicking on any civilization name opens up a context menu offering additional, lesser-used commands.
![Civilization context menu](images/Context_Menu.png)
### View
Switches active tab to this civilization's [information tab](Civilization-Information-Tab) (opens the tab, if necessary).
### Edit
Opens up an [edit dialog](Edit-Dialog) for this civilization, allowing you to modify anything about the civilization.
### Regress
Regresses the civilization (reduces its AST advancement by one step). Mostly needed by the level-9 Regression calamity.
### Undo Purchase
Returns any technological advancements purchased by this civilization this turn and resets the "Buy" button so purchases can be remade.