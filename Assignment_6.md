Caesar Cipher

The Caesar Cipher is an encryption/decryption method that shifts the alphabet.  For instance, if you have a cipher that shifts by 1, A would become B, B would become C, Z would wrap and become A. To decrypt that cipher you simply shift by -1.  It is a very simple cipher that is easily broken. 

![Output Image 1](https://github.com/brlcxc/CS101L/blob/main/Assignment_6/Screenshots/output.PNG)
Every time an encryption or decryption is complete the main menu is displayed. The first input is an encryption with the statement 'hello world'. The statement 'khoor zruog' is output. The user then decrypts that same statement to get 'hello world' as an output. Multiple other decryptions and encryptions are commenced. 

[Source Code py File](https://github.com/brlcxc/CS101L/blob/main/Assignment_6/Source_code/lab_week_6%20Final.py)
![Source Code Image 1](https://github.com/brlcxc/CS101L/blob/main/Assignment_6/Screenshots/source_code1.PNG)
![Source Code Image 2](https://github.com/brlcxc/CS101L/blob/main/Assignment_6/Screenshots/source_code2-2.PNG)
There is a function only for the main menu output. There are separate functions for the encryption and decryption. The last function is for the user input at the beginning. The user input function will activate the menu function and then activate either the encryption or decryption function. Finally the user input function is called again repeating the process. 