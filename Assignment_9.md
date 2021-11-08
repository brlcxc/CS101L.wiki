Kansas City Police Crime Data

This week you’ll read in a datafile containing crime information for 2019.  You will need to create the functions given below with the function signature given. Function signature means the definition of the name of the function as well as any parameters and return values.  There will again be a unit test file to assist you. Each one will also show an example in the shell. Once you write a function you can just hit F5 and then call the function from the shell to test it with different values.

![Output Image 1](https://github.com/brlcxc/CS101L/blob/main/Assignment_9/Screenshots/output_1.PNG)
The user incorrectly enters a file a couple of times before entering the correct file. The month with the highest crimes as well as the number of crimes in that month is output. The offense with the highest number of crimes as well as the total is output. The user is asked to input an offense. The number of that offense for each zip code is output.

[py file](https://github.com/brlcxc/CS101L/blob/main/Assignment_9/Source_code/Lab_Week_9_Final.py)
![Source Code Image 1](https://github.com/brlcxc/CS101L/blob/main/Assignment_9/Screenshots/sourcecode_1.PNG)
![Source Code Image 2](https://github.com/brlcxc/CS101L/blob/main/Assignment_9/Screenshots/sourcecode_2.PNG)
The program is mostly comprised of functions. Most of the functions return a dictionary. The read_in_file functions returns a list of lists which is converted into a dictionary by most functions. The final output utilizes a composition statement.