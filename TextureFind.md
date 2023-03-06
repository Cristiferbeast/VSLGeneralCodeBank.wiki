This Method returns the texture of an object, and can be invoked with the following,
![image](https://user-images.githubusercontent.com/121412458/222998957-b199b679-1d44-46f3-a921-5001980aafd0.png)
 
The code by which the Method runs is the following. Resulting in a easier accessibility of the method for newer programmers, as well as reducing the number of lines required to write it from 3 to 1 which can help make large programs which use lots of texture calls run more efficiently. 
![image](https://user-images.githubusercontent.com/121412458/222998971-52e8c186-f0ef-4890-8a0b-1879197a1b73.png)

 
TextureFind is used heavily within the SURS Database to write easier calls. If you are writing an add on for SURS from base please use the TextureFind Method to ensure compatibility and readability of your code.
