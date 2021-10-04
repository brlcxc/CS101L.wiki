Lab Week 4 - Functions

In this program you are going to simulate a slot machine in Pierson Hall.  The slot machine has 3 reels and each reel will have numbers ranging from 1 to 10.  The user can choose how many chips they start out with.  They are allowed to wager between 1 to the amount of bank they currently have on each spin.  If they match 3 numbers, they will win 10 times their wager.  If they match 2 numbers they will win 3 times their wager.

![Output Image 1](https://github.com/brlcxc/CS101L/blob/main/Assignment_4/Screenshots/week4_output.PNG)
The user is asked to input a starting amount of chips between 1 and 100. The user gives incorrect inputs twice so the question is asked again. The user is then asked to set an amount they want to wager. The inputs are again incorrect resulting in the question being asked again. The user then repeatedly wagers more chips resulting in more spins. The chips are wagered until they are all lost on the fourth spin. The user is asked if they want to play again. They first give an incorrect response but once asked again they say no.

[Source Code py File](https://github.com/brlcxc/CS101L/blob/main/Assignment_4/Source_code/Lab_Week_4.py)
![Source Code Image 1](https://github.com/brlcxc/CS101L/blob/main/Assignment_4/Screenshots/week4_sourcecode_1.PNG)
![Source Code Image 2](https://github.com/brlcxc/CS101L/blob/main/Assignment_4/Screenshots/week4_sourcecode_2.PNG)
When running, the majority of the program resides in one large while loop. The loop only exits when the user responds with 'no' when asked to play again. The inner while loop will only run when the bank is greater than 0. This means that the user will continuously be asked to wager until all of the chips are gone. Whenever a value is needed in this program, a unique function is called which returns a value back to the while loop. Many times in this program, the values returned are then input as parameters for another function.