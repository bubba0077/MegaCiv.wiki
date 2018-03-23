* [Setting up to Run a Game](Running-a-Game#setting-up-to-run-a-game)
* [Running a Game](Running-a-Game#running-a-game)
    * [Start a Game](Running-a-Game#start-a-game)
    * [Game Control by Phase](Running-a-Game#game-control-by-phase)<br/>
      &nbsp; &nbsp; [1 Tax Collection](Running-a-Game#1-tax-collection)<br/>
      &nbsp; &nbsp; [2 Population Expansion](Running-a-Game#2-population-expansion)<br/>
      &nbsp; &nbsp; [3 Movement](Running-a-Game#3-movement)<br/>
      &nbsp; &nbsp; [4 Resolve Conflicts](Running-a-Game#4-resolve-conflicts)<br/>
      &nbsp; &nbsp; [5 City Construction](Running-a-Game#5-city-construction)<br/>
      &nbsp; &nbsp; [6 Trade Card Acquisition](Running-a-Game#6-trade-card-acquisition)<br/>
      &nbsp; &nbsp; [7 Trade](Running-a-Game#7- Trade)<br/>
      &nbsp; &nbsp; [8 Calamity Selection](Running-a-Game#8-calamity-selection)<br/>
      &nbsp; &nbsp; [9 Calamity Resolution](Running-a-Game#9-calamity-resolution)<br/>
      &nbsp; &nbsp; [10 Special Abilities](Running-a-Game#10-special-abilities)<br/>
      &nbsp; &nbsp; [11 Remove Surplus Population](Running-a-Game#11-remove-surplus-population)<br/>
      &nbsp; &nbsp; [12 Civilization Advances Acquisition](Running-a-Game#12-civilization-advances-acquisition)<br/>
      &nbsp; &nbsp; [13 AST Alteration](Running-a-Game#13-ast-alteration)
    * [Other Actions](Running-a-Game#other-actions)
        * [Retire a Player](Running-a-Game#retire-a-player)
        * [Fixing Problems](Running-a-Game#fixing-problems)

# Setting Up to Run a Game
While the MegaCiv software is flexible, the recommended configuration is to have one "main" client computer with at least two displays, one of which is a big-screen display located where everyone can see it during play. The main computer will be used for updating status information (census, city count, etc.) and coordinating phases by displaying the order via sorting the AST. Additional computers primarily serve as additional locations for players to purchase technological advancements during the acquisition phase, and can also be used by players to inquire about game status (requirements, advancements owned, etc.).

When you login for the first time on a computer, you will be asked to provide a user name. Currently this is used by the server log to explain which client sent which commands, but otherwise is of no importance.

# Running a Game
## Start a Game
1. In the "Game" menu, choose "New Game"

   ![New Game Menu](images/New_Game_Menu.png)

2. Select the settings for this game:

   ![New Game Dialog](images/New_Game_Dialog.png)

    * Number of civilizations
    * Region (if 9 civilizations or fewer, West or East)
    * Difficulty (Basic or Expert)
  
   If you want to play with a custom set of civilizations, you can toggle the "Custom Setup" button and choose specific civilizations. Otherwise, you will use the standard civilizations for the player count and region.
   
   If you choose a player count that usually uses starting credits (5, 6, and 12), the game will default to using them. If you wish to not use them, you can uncheck the necessary checkbox.

3. Enter player names next to the civilizations.
4. If you want to randomize player assignments, the "Randomize Players" button will shuffle the players.

Once you are satisfied with all of the game settings, hit OK and the game will start.

## Game Control by Phase
### 1. Tax collection
* [Reset AST table sort to AST](AST-tab#sorting-the-table).
### 2. Population expansion
* After expansion, use the "Take Census" button to take the census. This can safely be skipped for the first couple censuses until civilizations have a different population.<br/>
   ![Census dialog](images/Census.png)
### 3. Movement
* Sort AST table by descending population for movement order. (The Military advance is applied correctly so those civilizations are shown at the bottom of the list.)<br/>
   ![Table sorted by population](images/Pop_Sort.png)
### 4. Resolve conflicts
### 5. City construction
* After city construction, use the "Update Cities" button to update everyone's number of cities.<br/>
   ![City dialog](images/Cities.png)
### 6. Trade card acquisition
* Sort AST table by ascending city count. distribute trade cards in the order shown. Then each civilization gets the option to purchase additional cards in the same order.<br/>
   ![Table sorted by cities](images/City_Sort.png)
### 7. Trade
* Set the time limit for the trade session by clicking the "Set" button next to the timer. We use a number of minutes equal to the highest city count (plus one when playing with both East and West).  
   ![Clock set dialog](images/Clock_Set.png)
* [Optional] Switch to the Trade tab on the large display screen, which will list the frequency of trade cards in each deck<br/>    
   ![Trade tab](images/Trade_Tab.png)
* When everyone is ready, click the "Run" button to start the timer. Timer will give a warning beep with one minute remaining, 15 seconds, and each second from 5 to 1.<br/>
   ![Clock](images/Clock_Run.png)
### 8. Calamity Selection
### 9. Calamity Resolution
* If someone suffers the Level-9 Regression calamity, right-click on their civilization and choose "Regress".<br/>
   ![Civilization context menu](images/Regress_Menu.png)<br/>
   ![Confirm regression dialog](images/Regress_Confirm.png)
### 10. Special Abilities
* If you switched the large display to the Trade tab, switch it back to the AST table.
* Sort AST table by AST-position if multiple civilizations have special abilities to use.<br/>    
![Table sorted by AST position](images/AST_Position_Sort.png)
### 11. Remove surplus population
* After city support is checked, use the "Update Cities" button to update everyone's number of cities.
### 12. Civilization Advances Acquisition
* Sort the AST table by descending AST-position order.
* Each player chooses which advances they wish to purchase and enters it into the computer by clicking the "Buy" button next to their civilization.<br/>
   ![Buy button](images/Buy_Button.png)
* The [purchase dialog](Buy-Dialog) displays the base cost as well as the current cost for all advances based on all previous purchases and starting credits. Discounts when purchasing advances with Library or Anatomy are applied as well.<br/>    
    ![Purchase dialog](images/Buy_Dialog.png)
* If Monument or Written Record are selected, the desired credits should also be selected using the pulldown lists underneath (5 credits for each).<br/>
   ![List to choose credits](images/Buy_Writing.png)
* Once a civilization has made a purchase, their "Buy" button will be greyed out.
* Although this phase is technically done in AST-position order, it is usually best to allow players to purchase advances simultaneously (using multiple computers, if available). If a player purchases an advance that impacts someone later in order such that they want to make a change (or for some other reason), they can undo their purchase by right-clicking on their civilization name and choosing "Undo Purchase".<br/>
   ![Undo buy menu option](images/Buy_Undo.png)
    
### 13. AST Alteration
* Click the "Advance AST" button. This will display the requirements to advance for each civilization. Based on the current advances and city count (which we updated after (11)), civilizations eligible to advance will automatically be checked. Click OK to confirm and advance the AST, increment turn counter, and reset the Buy buttons. If playing the "Advanced" AST table, a "regress" button will also be shown and be checked if applicable.<br/>
   ![Advance AST dialog](images/Advance.png)
* Late in the game, you may want to briefly sort by Victory Points so everyone has an idea of who is winning and where they stand.<br/>
   ![Table sorted by VP](images/VP_Sort.png)

## Other actions
### Retire a player
If a player needs to leave the game early, you can remove the player from the list by clicking the Game menu and choosing "Retire a Player". This will permanently remove the player and cannot be undone.<br/>
![Retire menu](images/Retire_Menu.png)<br/>
![Retire dialog](images/Retire_Dialog.png)<br/>
![Retire confirmation dialog](images/Retire_Confirm.png)

### Fixing problems
There are a couple of mechanisms to correct a civilization's data if there is an error:
* The current round advance purchases can be undone by right-clicking on the civilization and choosing "Undo Purchase" [this mechanism is mentioned above].
* For more serious problems, right-click on the civilization and choosing "Edit". This will bring up an edit dialog where nearly everything about a civilization can be altered.<br/>   
   ![Edit menu option](images/Edit_Menu.png)<br/>   
   ![Edit dialog](images/Edit_Dialog.png)
