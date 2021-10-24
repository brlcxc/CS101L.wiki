Fuel Economy

In this lab we’ll write a program to read through a file containing information about fuel economy and output the results to a file above a threshold that the user gives.  If the user wants to see all vehicles with a combined mpg greater than 50, then your program will output that information to the file of their choosing.
![Output Image 1](https://github.com/brlcxc/CS101L/blob/main/Assignment_7/Screenshots/output.PNG)
The user incorrectly inputs the minimum mpg three times before finally correctly entering 80. Both an invalid input and output file are given which results in an error message. Two of the values in the file could not be converted and an error message is displayed for each of those values. 
![Output file](https://github.com/brlcxc/CS101L/blob/main/Assignment_7/Screenshots/file_info.PNG)
This is the appearance of the output file when the minimum mpg is chosen as 20.

[Source Code py File](https://github.com/brlcxc/CS101L/blob/main/Assignment_7/Source_code/Lab_week_7_Final.py)
![Source Code Image 1](https://github.com/brlcxc/CS101L/blob/main/Assignment_7/Screenshots/source_code1.PNG)
![Source Code Image 2](https://github.com/brlcxc/CS101L/blob/main/Assignment_7/Screenshots/source_code2.PNG)
The program primarily consists of functions. car_info() is first called which returns the variable mpg_input. That variable is passed to file_input() which gets the input file. The output_file() function is called within this function as well as the function used to write the data. The mpg_input, row of the input file, and output file are all passed to the writing function.
