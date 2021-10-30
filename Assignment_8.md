Weighted Grades
We’re going to work on something that is important to all students, grade weighting. Our program will allow the user to enter 2 types of grades; Tests and Programs. Each of our scores is assumed to be out of 100, so we only need the users score. The tests are 60% of a student’s grade, while the assignments are 40%. In order to calculate the final score, we multiply the mean score of the tests by 0.6 and add it to the mean of assignments multiplied by 0.4.
![Output Image 1](https://github.com/brlcxc/CS101L/blob/main/Assignment_8/Screenshots/output_1.PNG width = 100)
![Output Image 2](https://github.com/brlcxc/CS101L/blob/main/Assignment_8/Screenshots/output_2.PNG)
![Output Image 3](https://github.com/brlcxc/CS101L/blob/main/Assignment_8/Screenshots/output_3.PNG)
![Output Image 4](https://github.com/brlcxc/CS101L/blob/main/Assignment_8/Screenshots/output_4.PNG)
The user first chooses to display the scores. There are no current scores so n/a is displayed in the categories. Two tests are added. One 90 and the other 95. Four assignments are added which are 70, 83, 88, 103. The user attempts to remove assignment 100; however, it does not exist. The user removes assignment 103. The user displays the scores and exits the program. 

[Source Code py File](https://github.com/brlcxc/CS101L/blob/main/Assignment_8/Source_code/Lab_Week_8_Final.py)
![Source Code Image 1](https://github.com/brlcxc/CS101L/blob/main/Assignment_8/Screenshots/sourcecode_1.PNG)
![Source Code Image 2](https://github.com/brlcxc/CS101L/blob/main/Assignment_8/Screenshots/sourcecode_2.PNG)
![Source Code Image 3](https://github.com/brlcxc/CS101L/blob/main/Assignment_8/Screenshots/sourcecode_3.PNG)
There's a function that includes all of the options for the user. That function activates another function depending on the user input. Values for the display scores all originate from the lists of the grades. Built in functions such as max and min are used on the lists. If nothing is in the lists an error is raised and n/a is put as the output.