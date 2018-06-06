<html>
<h1 align="center">ICP 1</h1>
<h3>Program 1: To print the version</h3>
<h4>Use import sys</h4>
<i>print(sys.version)</i> 
<h3>Program 2a.Take the user first name and last name and then print it in reverse order</h3>
<p>Take First Name & Last Name</p>
<i>firstname=input("Enter First Name:")</i><br>
<i>lastname=input("Enter Last Name:")</i>
<h4>To print the name reverse in reverse order:</h4>
<i>print(Name[::-1])</i>
<h3>Program 2b.To take two numbers from user and find their quotient and remainder. Print it</h3>
<p>Take number 1 and number 2 as inputs from user</p>
<i>Num1=int(input("Enter Number 1:"))</i><br>
<i>Num2=int(input("Enter Number 2:"))</i><br>
<b>Calculate quotient & remainder</b><br>
<i>quotient=Num1//Num2</i><br>
<i>remainder=Num1%Num2</i>

<h3>Program 3.Write a python program toThis is a number guess exercise. First pick a random digit via program i.e. 0,1,2,3,4,5,6,7,8,9Ask the user to guess the digit randomly picked by your program. Then print whether the number guess by the user is exactly matched or below the random number or above the random number. Also, your program should explain the rules of this number guess game to the user.</h3>
<p>Use import random </p>
<p>To guess the random number in range 0-9: <b><i> random.randint(0,9)</i></b></p>
<p>Take the Guess Number from user: <b><i>GuessNum = int(input("Guess the Number:"))</i></b></p>
   <pre>

    if GuessNum>x:
        print("Number is Greater")
    elif GuessNum<x:
        print("Number is Less")
    else:
        print("Number is PERFECT!!")
        break
</pre>
<p>If Guess number is equal to random number then it prints "Number is PERFECT!!"</p
</html>