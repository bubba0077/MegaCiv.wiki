The purchase dialog is where players will purchase advancements for their civilization. The total cost of the purchase is automatically calculated, including all applicable discounts.<br/>
![Purchase dialog](images/Buy_Dialog.png)

## Sorting
![Sort row of purchase dialog](images/Buy_Dialog_Sort.png)
The top row of the purchase dialog shows the civilization and allows you to sort the advancements by one of three methods:
* Alphabetical [default]
* Base cost<br/>
  Cost printed on card.
* Current cost<br/>
  Cost considering all existing discounts, but not joint purchase discounts from Anatomy or Library.

## Purchase Area
![Advancement list of purchase dialog](images/Buy_Dialog_Advancements.png)
The bulk of the purchase dialog is where advancements for purchase are chosen. Each has two costs displayed: the current cost and the base cost. The advancement type icons are also shown. Advancements that have already been purchased will have no cost and the checkbox will be disabled. If you mouse-over any technology, a popup displaying the full card will appear.<br/>
![Advancement tooltip](images/Buy_Dialog_Advancements_Tooltip.png)<br/>
The total cost of the purchase will be calculated and appear on the [Buy Button](Buy-Dialog#Buy-Button). The VP to be gained is displayed next to the buy button.

## Additional Credits from Monument and Written Record
If the player is purchasing Monument and/or Written Record, the drop-down selectors will become active, allowing the player to select which advancement types to receive credits for. Each choice is worth 5 credits of the chosen type.
![Additional credit drop-down selectors](images/Buy_Dialog_Additional_Credits.png)

## Shopping Assistant
![Shopping Assistant](images/Buy_Dialog_Shopping_Assistant.png)<br/>
The shopping assistant is an optional feature that can make purchasing even easier. It is only activated if the Budget is set to greater than zero.
* If the "Disable Overbudget" box is checked, all advancements that cost more than your budget will be disabled, making it clearer to see what you can afford.
   ![Shopping assistant disabling over-budget advancements](images/Buy_Dialog_Shopping_Assistant_Disabled.png)
* The "Maximize VP" button will determine the combination of advancements that will yield the most victory points for the given budget (and the cheapest combination within that set). Useful near the end of the game when you only care about the points and not the abilities granted. <i>Optimization may take a while for really large budgets.</i>
   ![Shopping assistant optimizing VP gained](images/Buy_Dialog_Shopping_Assistant_Optimize.png)

## Controls
![Purchase dialog controls](images/Buy_Dialog_Controls.png)
### Buy Button
The buy button shows the total cost of your purchase. The VP that would be gained is also shown to the left of the button. Pressing the button will finalize your purchase and close the dialog.

If you need to undo your purchase after it has been entered, that can be done from the [AST tab](AST-tab#Context-Menu).

### Reset Button
The reset button will uncheck all boxes and set the shopping assistant budget to zero (off). The sort order will <i>not</i> be changed.