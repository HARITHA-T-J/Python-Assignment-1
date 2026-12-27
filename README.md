# Python-Assignment-1
Data Structures - Strings &amp; Tuples
1. String Concatenation:
Write a Python program that takes two strings i.e string 1 “Hello ”, string 2 get name as input from the user and concatenates them together. Display the concatenated string as
the output using the syntax,
string1="HELLO  "
string2=input("Enter your name: ")
Now concatenate string 3 “, welcome to Python programming” to the existing string and display the output string using the syntax,
string3=string1+string2
print(string3)
string4 = string3 + " , WELCOME TO PYTHON PROGRAMMING"
print(string4)
2. String Slicing and Indexing:
Write a Python program using the above concatenated string as input and performs the following tasks using the syntax,
a. Print the first character of the string.
print(string4[0])
b. Print the last character of the string
print(string4[-1])
Print the first 5 characters of the string
print(string4[:5])
d. Print the last 11 characters of the string
print(string4[-11:])
e. Print the string in reverse.
print(string4[::-1])
f. Use slicing and print the word “Python” from the existing string.
print(string4[28:34])
3. String Methods:rite a Python program that takes a string, strM = “Python beginner tutorial”
4. a. Convert the sentence to uppercase.
5. print(strM.upper())
6. b. Convert the sentence to lowercase.
print(strM.lower())
c. Use Capitalize and return the sentence to the original input form.
print(strM.capitalize())
d. Count the total number of occurrences of character ‘t’ in the string.
strM="PYTHON BEGINNER TUTORIAL"
print(strM.count("T"))
e. Replace all occurrences of “Python” with “Machine Learning” in the input string strM = “Python beginner tutorial”
print(strM.replace("PYTHON","MACHINE LEARNING"))
Tuples (Creation, Modification and Access) :
Create 1st tuple with values -> (10, 20, 30), 2nd tuple with values -> (40, 50, 60):
t=(10,20,30)
t1=(40,50,60)
a. Concatenate the two tuples and store it in “t_combine”
t_combine=t+t1
print(t_combine)
b. Repeat the elements of “t_combine” 3 times
print(t_combine *3)
c. Access the 3rd element from “t_combine”
print(t_combine[2])
d. Access the first three elements from “t_combine”
print(t_combine[:3])
e. Access the last three elements from “t_combine”
print(t_combine[-3:])


