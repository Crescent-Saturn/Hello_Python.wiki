###Memory

As usual, we suggest that you start from the [program template](http://www.codeskulptor.org/#examples-memory_template.py) for this mini-project.

1. Model the deck of cards used in Memory as a list consisting of 16 numbers with each number lying in the range [0,8) and appearing twice. We suggest that you create this list by concatenating two list with range [0,8) together. Use the Docs to locate the list concatenation operator.

    >Solution: 
    ```python
    cards = range(8)
    cards.extend(range(8))
    ```

2. Write a draw handler that iterates through the Memory deck using a [[for]] loop and uses [[draw_text]] to draw the number associated with each card on the canvas. The result should be a horizontal sequence of evenly-spaced numbers drawn on the canvas.
    >Solution:
    ```python
    canvas.draw_text(str(cards[n]), [n_p,70], 50, "White") # N_p: Number position
    ```
    
3. Shuffle the deck using [[random.shuffle()]]. Remember to debug your canvas drawing code before shuffling to make debugging easier.
    >Solution:
    remember not put this in the loop nor the function
    ```python
    random.shuffle(cards)
    ```
    
4. Next, modify the draw handler to either draw a blank green rectangle or the card's value. To implement this behavior, we suggest that you create a second list called [[exposed]]. In the [[exposed]] list, the ith entry should be [[True]] if the ith card is face up and its value is visible or [[False]] if the ith card is face down and its value is hidden. We suggest that you initialize exposed to some known values while testing your drawing code with this modification.
    >Solution:
    
    ```python
    exposed = range(16)
    for i in exposed:
        exposed[i] = False
    if exposed[n]:
        canvas.draw_text(str(cards[n]), [n_p,70], 50, "White")  # N_p: Number position
    else:
        canvas.draw_polygon(c_p, 2, 'White','Green')    
    ```

5. Now, add functionality to determine which card you have clicked on with your mouse. Add an event handler for mouse clicks that takes the position of the mouse click and prints the index of the card that you have clicked on to the console. To make determining which card you have clicked on easy, we suggest sizing the canvas so that the sequence of cards entirely fills the canvas.

6. Modify the event handler for mouse clicks to flip cards based on the location of the mouse click. If the player clicked on the ith card, you can change the value of [[ exposed[i] ]] from [[False]] to [[True]]. **If the card is already exposed, you should ignore the mouseclick**. At this point, the basic infrastructure for Memory is done.
    >Solution:

    ```python
        ind = pos[0]//w
        if not exposed[ind]:
            exposed[ind] = True
        else:
            pass 
    ```

7. You now need to add game logic to the mouse click handler for selecting two cards and determining if they match. We suggest following the game logic in the [example code](http://www.codeskulptor.org/#examples-memory_states.py) discussed in the Memory video. State 0 corresponds to the start of the game. In state 0, if you click on a card, that card is exposed, and you switch to state 1. State 1 corresponds to a single exposed unpaired card. In state 1, if you click on an unexposed card, that card is exposed and you switch to state 2. State 2 corresponds to the end of a turn. In state 2, if you click on an unexposed card, that card is exposed and you switch to state 1. **Note that if you are having difficulty with steps 6 and 7, please consult the tips #5 and #6 on the [Code Clinic tips page](https://www.coursera.org/learn/interactive-python-2/supplement/Vijix/code-clinic-tips)**.
    >Solution:
    ```python
def mouseclick(pos):
    # add game state logic here
    global exposed, state, set_text, c1, c2  
    if state == 0:
        ind = pos[0]//w
        if not exposed[ind]:
            exposed[ind] = True
            c1 = ind
        else:
            pass  
        state = 1   
    elif state == 1:
        ind = pos[0]//w
        if not exposed[ind]:
            exposed[ind] = True
            c2 = ind
        else:
            pass   
        state = 2
    else:
        ind = pos[0]//w    
        if not exposed[ind]:
            if cards[c1] != cards[c2]:
                exposed[c1] = False
                exposed[c2] = False  
            exposed[ind] = True
            c1 = ind
        else:
            pass        
        set_text += 1
        label.set_text("Turns = "+str(set_text))
        state = 1
   ```

8. Note that in state 2, you also have to determine if the previous two cards are paired or unpaired. If they are unpaired, you have to flip them back over so that they are hidden before moving to state 1. We suggest that you use two global variables to store the index of each of the two cards that were clicked in the previous turn.

9. Add a counter that keeps track of the number of turns and uses set_text to update this counter as a label in the control panel. (BTW, Joe's record is 12 turns.) This counter should be incremented after either the first or second card is flipped during a turn.
    >Solution: **This line should be inserted in the function!!!**
    ```python
            label.set_text("Turns = "+str(set_text))
    ```

10. Finally, implement the new_game() function (if you have not already) so that the "Reset" button reshuffles the cards, resets the turn counter and restarts the game. All cards should start the game hidden.
    >Solution:
    ```python
    def new_game():
         global state,exposed,set_text
         state = 0
         set_text = 0
         exposed = range(16)
         for i in exposed:
             exposed[i] = False
    ```
   

11. (Optional) You may replace the draw_text for each card by a draw_image that uses one of eight different images.

The final game code can be found [HERE](http://www.codeskulptor.org/#user41_Lx0a627oFf_0.py).  
Click the **RUN** to play.