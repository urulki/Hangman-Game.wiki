Welcome to the Hangman-Game wiki!

The hangman is a very populare game we use to play on free time at any age.

![](https://image.noelshack.com/fichiers/2019/46/3/1573660690-ingame.png)

So to do this game we need only two scripts.

The GameManager : 

![](https://image.noelshack.com/fichiers/2019/46/3/1573660690-gamemanager-1.png)

The variables : 

- LetterBoxes -> a list of letterBoxes components (see below)

- Letters -> a dictionary storing letters as char variables for the key, and the corresponding button as value.

- WordsToFind -> the list of the words we will pick one randomly in for a Game.

- WrongLet -> a dictionary taking char as key (the chars not in the word) and a text component as value 

- LetterButtonPanel -> the panel which is use as parent of the letters' button.

- LetterButtonPrefab -> the prefab of the letters' button.

- LetterBoxPrefab -> the prefab of the gameobjects we will use to draw the word advancement.

- WrongLBHandler -> the GameObject we will use as parent to put the texts containing the wrong letters.

- WrongLBPrefab -> the prefab of the wrong letters' texts.

- WordZone -> the parent for the letterBoxes.

- StartButton -> th button to launch the game.

- MaxTries -> the max number of wrong answer.

The Awake method : 

- We add the method SetupGame to the OnClick event of the StartButton.

- We add only one word to the list of words for this demo.

OnGUI method : 

- we get the current eventsystem in a temp variable.

- if the name of the clicked element have only one letter in we get the letter linked to the button (the letters button have the letters as name so only one character) then we launchthe checkLetterMethod for this letter.

![](https://image.noelshack.com/fichiers/2019/46/3/1573660690-gamemanager-2.png)

SelectWordToFind method : 

- we pick one of the words int the list off available words and store it in a variable to access it later.

- we store the first letter of this word in a variable.

- for each letter of the word we instantiate a letterBox then we add it to the corresponding list

- we draw the first letter and the other same letters if it had multiple in and we also draw whitespaces.

- then we unable the button corresponding to the first letter.

SetupButtons method : 

- For every 26 letters we create, rename a button with the letter linked in.

- we had it to the dictionary with the letter as key and the button linked as value.

SetupGame method : 

- we call the two previous methods.

![](https://image.noelshack.com/fichiers/2019/46/3/1573663768-gamemanager-3.png)

CheckLetters method : 

- we check in each letterboxes if the linked letter correspond to the clicked button

- if it is in the word to find we draw it, however we add the letter clicked in the wrong letters with the DrawWL method.

- finally we unable the clicked button and check victory.

CheckVictory method : 

-  we concatenate all the coontents of the letters boxes if it correspond exactly to the word to find we win.

DrawWL method : 

- we check if the letter is not already in the wrong letters

- if not we had a text to the wrongletter handler and draw the letter in.

- we launch the checkloose method.

CheckLoos method : 

- If we used all our tries we loose.