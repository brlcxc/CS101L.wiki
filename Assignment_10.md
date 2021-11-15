Word Count

In this Exam you will ask the user for a text file to read.  You’ll want to read all the words and output a count of the words that are used the most.  ( We’ll only be concerned with words that have a length greater than 3 )  
![Output Image 1](https://github.com/brlcxc/CS101L/blob/main/Assignment_10/Screenshots/output_1.PNG)
![Output Image 2](https://github.com/brlcxc/CS101L/blob/main/Assignment_10/Screenshots/output_2.PNG)
For the first output the file is incorrectly input at first. the correct file is entered at the top 10 words are output. There are only seven words so seven words are output. The number of words that occur once and the number of unique words are output. For the second output the file is entered and the top ten words are output.
![Code](https://github.com/brlcxc/CS101L/blob/main/Assignment_10/Screenshots/code.PNG)
The file is first checked. Then a list of words is created after first stripping off an punctuation. One for loop assigns each word a value with their number of occurrence. A nested for loop is responsible for outputting the top 10 words. A filter function is used to return only unique words.