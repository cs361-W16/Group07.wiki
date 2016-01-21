Assignment 1 User Stories

Card:

	1) As a user, I want the deal button to deal 4 new cards so that I can play the game.
	2) As a user, I want to move a card to an empty space so that the card underneath it becomes playable.
	3) As a user, I want a deck that contains 52 cards so that I am able to play the game.
	4) As a user, I want to know when the game ends, so that I can see if I won.




Conversation:


        1) We want to add this essential functionality in order for the player to be able to play the game.
        2) Adding this will help increase the ability to win as the cards need to be shuffled around to remove other cards
        3) Having 52 card objects will make a complete deck so that the game can be played correctly
        4) Check the board and see if there are any valid moves left and if there are any cards left in the deck. This
           help the user see if they won or lost.



Confirmation:


        1) Use the deal button provided to see if cards are added to the columns. Check if the four columns are not empty
           and if they are not empty, the test has passed.
        2) Have an empty column x and move a card to it. Check if column x is empty, if it is empty the test has not
           passed, otherwise it has passed.
        3) Call a function in the model to check if the deck contains 52 cards
        4) Call a function in the model to see if there are any valid moves left, if there are no cards left in the deck, 
           and if there are more than 4 cards on the board (not aces).