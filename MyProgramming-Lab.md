# Starting Out with Python


### MPL Warmup
<details><summary>60002</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; CodeLab replaces
<details><summary>answer:key:</summary>

```python
 none of the above				# (--the textbook. the instructor. the homework programs.--)
```
</details></details>

<details><summary>60001</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; CodeLab is
<details><summary>answer:key:</summary>

```python
an online set of interactive exercises with immediate feedback
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; t-turing
<details><summary>60006</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A British logician, whose last name was ________ was the founder of Computer Science.
<details><summary>answer:key:</summary>

```python
Turing
```
</details></details>

### Chapter 1 Introduction to Computers and Programming

### Chapter 2 Input, Processing, and Output

### Chapter 3 Decision Structures and Boolean Logic

### Chapter 4 Repetition Structures
#### &nbsp;&nbsp;&nbsp;&nbsp; 4.2 The while Loop: a Condition-Controlled Loop
<details><summary>51180</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Use the variables k and total to write a while loop that computes the sum of the squares of the first 50 counting numbers, and associates that value with total. Thus your code should associate 1*1 + 2*2 + 3*3 +... + 49*49 + 50*50 with total. Use no variables other than k and total. Instructor Notes: Note: You must use a while statement.
<details><summary>answer:key:</summary>

```python
k = 1
total = 0
while k < 51:
    total += k ** 2
    k += 1
```
</details></details>

<details><summary>51181</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that n refers to a positive int use a while loop to compute the sum of the cubes of the first n counting numbers, and associate this value with total. Use no variables other than n, k, and total.
<details><summary>answer:key:</summary>

```python
k = 0
total = 0
while k < n:
	total += (k + 1) ** 3
	k += 1
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 4.3 The for Loop: a Count-Controlled Loop
<details><summary>51176</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Use two variables k and total to write a for loop to compute the sum of the squares of the first 50 counting numbers, and store this value in total. Thus, your code should put 1*1 + 2*2 + 3*3 +... + 49*49 + 50*50 into total. Use no variables other than k and total.
<details><summary>answer:key:</summary>

```python
total = 0
for k in range(0, 50):
	total += (k + 1) ** 2
```
</details></details>

<details><summary>51259</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Associate the average of the numbers from 1 to n (where n is a positive integer value) with the variable avg.
<details><summary>answer:key:</summary>

```python
avg = 0
for i in range(1, n + 1):
	avg += i

	if i == n:
		avg /= i
```
</details></details>

<details><summary>51250</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Assume there is a variable, h already associated with a positive integer value. Write the code necessary to compute the sum of the first h perfect squares, starting with 1. (A perfect square is an integer like 9, 16, 25, 36 that is equal to the square of another integer (in this case 3*3, 4*4, 5*5, 6*6 respectively).) Associate the sum you compute with the variable q. For example, if h is 4, you would assign 30 to q because the first 4 perfect squares (starting with 1) are: 1, 4, 9, 16 and 30==1+4+9+16.
<details><summary>answer:key:</summary>

```python
q = 0
for i in range(1, h + 1):
	q += i ** 2
```
</details></details>

<details><summary>51286</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; An arithmetic progression is a sequence of numbers in which the distance (or difference) between any two successive numbers if the same. This in the sequence 1, 3, 5, 7, ..., the distance is 2 while in the sequence 6, 12, 18, 24, ..., the distance is 6. Given the positive integer distance and the positive integer n, associate the variable sum with the sum of the elements of the arithmetic progression from 1 to n with distance distance. For example, if distance is 2 and n is 10, then sum would be associated with 25 because 1+3+5+7+9 = 25.
<details><summary>answer:key:</summary>

```python
sum = 0
for i in range(1, n + 1, distance):
	sum += i
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 4.4 Calculating a Running Total
<details><summary>51094</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a variable bridge_players, write a statement that increases its value by 4.
<details><summary>answer:key:</summary>

```python
bridge_players += 4
```
</details></details>

<details><summary>51189</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write a statement that increments total by the value associated with amount. That is, add the value associated with amount to that associated with total and assign the result to total.
<details><summary>answer:key:</summary>

```python
total += amount
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 4.5 Sentinels
<details><summary>51097</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write a loop that reads strings from standard input, where the string is either "duck" or "goose". The loop terminates when "goose" is read in. After the loop, your code should print out the number of "duck" strings that were read. Instructor Notes: 1. When you input the string, do not use a prompt message. To input the string use: variable = input() 2. When you print the final result, only print the number of ducks. Do not print any text with the result.
<details><summary>answer:key:</summary>

```python
ducks = 0

strings = input()
while strings != "goose":
	ducks += 1
	strings = input()

print(ducks)
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 4.6 Input Validation Loops
<details><summary>51135</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; You have a unique ID number, which is represented by the variable id, containing a string of numbers. Write a program that continuously takes strings to standard input. If the string is not your ID number, print "This is not your ID number." If it is, print "This is your ID number: " followed by the number, and terminate the loop.
<details><summary>answer:key:</summary>

```python
while input() != id:
	print("This is not your ID number.")
else:
	print("This is your ID number:", id)
```
</details></details>

<details><summary>51136</summary>

### Chapter 5 Functions
#### &nbsp;&nbsp;&nbsp;&nbsp; 5.2 Defining and Calling a Function
<details><summary>51073</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write the code to call the function named send_signal. There are no parameters for this function.
<details><summary>answer:key:</summary>

```python
send_signal()
```
</details></details>

<details><summary>51136</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write a definition of the function printDottedLine, which has no parameters and doesn't return anything. The function prints to standard output a single line consisting of 5 periods (".").
<details><summary>answer:key:</summary>

```python
def printDottedLine():
	print(".....")
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 5.5 Passing Arguments to Functions
<details><summary>51144</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Assume that print_error_description is a function that expects one int parameter and returns no value. Write a statement that invokes the function print_error_description, passing it the value 14.
<details><summary>answer:key:</summary>

```python
print_error_description(14)
```
</details></details>

<details><summary>51075</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write the code to call a function named send_variable and that expects a single int parameter. Suppose a variable called x refers to an int. Pass this variable as an argument to send_variable.
<details><summary>answer:key:</summary>

```python
send_variable(x)
```
</details></details>

<details><summary>51075</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write the code to call a function named send_variable and that expects a single int parameter. Suppose a variable called x refers to an int. Pass this variable as an argument to send_variable.
<details><summary>answer:key:</summary>

```python
send_variable(x)
```
</details></details>

<details><summary>51076</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write the code to call a function named send_two and that expects two parameters: a float and an int. Invoke this function with 15.955 and 133 as arguments.
<details><summary>answer:key:</summary>

```python
send_two(15.955, 133)
```
</details></details>

<details><summary>51145</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given print_larger, a function that expects two parameters and returns no value and given two variables, sales1 and sales2, that have already been defined, write a statement that calls print_larger, passing it sales1 and sales2.
<details><summary>answer:key:</summary>

```python
print_larger(sales1, sales2)
```
</details></details>

<details><summary>51137</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write the definition of a function printGrade, which takes one parameter containing a string value and returns nothing. The function prints "Grade: " followed by the string parameter.
<details><summary>answer:key:</summary>

```python
def printGrade(grade):
	print("Grade:", grade)
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 5.7 Introduction to Value-Returning Functions: Generating Random Numbers
<details><summary>51146</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that add, a function that expects two int parameters and returns their sum, and given that two variables, euro_sales and asia_sales, have already been defined: Write a statement that calls add to compute the sum of euro_sales and asia_sales and that associates this value with a variable named eurasia_sales.
<details><summary>answer:key:</summary>

```python
eurasia_sales = add(euro_sales, asia_sales)
```
</details></details>

<details><summary>51147</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Assume that to_the_power_of is a function that expects two int parameters and returns the value of the first parameter raised to the power of the second parameter. Write a statement that calls to_the_power_of to compute the value of cube_side raised to the power of 3 and that associates this value with cube_volume.
<details><summary>answer:key:</summary>

```python
cube_volume = to_the_power_of(cube_side, 3)
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 5.8 Writing Your Own Value-Returning Functions
<details><summary>51155</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write the definition of a function twice, that receives an int parameter and returns an int that is twice the value of the parameter.
<details><summary>answer:key:</summary>

```python
def twice(value):
	return value * 2
```
</details></details>

<details><summary>51139</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write the definition of a function square which recieves a parameter containing an integer value and returns the square of the value of the parameter.
<details><summary>answer:key:</summary>

```python
def square(side):
	return side ** 2
```
</details></details>

<details><summary>51156</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write the definition of a function add, that receives two int parameters and returns their sum.
<details><summary>answer:key:</summary>

```python
def add(num1, num2):
	return num1 + num2
```
</details></details>

<details><summary>51105</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write a function min that has three str parameters and returns the smallest. (Smallest in the sense of coming first alphabetically, not in the sense of "shortest".)
<details><summary>answer:key:</summary>

```python
def min(str1, str2, str3):
	if str1 < str2 and str1 < str3:
		return str1
	elif str2 < str1 and str2 < str3:
		return str2
	else:
		return str3
```
</details></details>

<details><summary>51140</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write the definition of a function add which recieves two parameters containing integer values and returns their sum.
<details><summary>answer:key:</summary>

```python
def add(int1, int2):
	return int1 + int2
```
</details></details>

<details><summary>51151</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write the definition of a function oneLess which recieves a parameter containing an integer value and returns an integer whose value is one less than the value of the parameter.
<details><summary>answer:key:</summary>

```python
def oneLess(value):
	return value - 1
```
</details></details>

<details><summary>51157</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Define a function called isPositive that takes a parameter containing an integer value and returns True if the paramter is positive or False if the parameter is negative or 0.
<details><summary>answer:key:</summary>

```python
def isPositive(value):
	return value > 0
```
</details></details>

<details><summary>51159</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Define a function called isSenior that takes a parameter containing an integer value and returns True if the parameter is greater than or equal to 65, and False otherwise.
<details><summary>answer:key:</summary>

```python
def isSenior(value):
	return value >= 65
```
</details></details>

<details><summary>51164</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Define a function called isEven that takes a parameter containing an integer value and returns True if the parameter is even, and False otherwise.
<details><summary>answer:key:</summary>

```python
def isEven(value):
	return value % 2 == 0
```
</details></details>

<details><summary>51174</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Define a function called min that takes two parameters containing integer values and returns the smaller integer of the two. If they have equal value, return either one.
<details><summary>answer:key:</summary>

```python
def min(value1, value2):
	return value1 if value1 < value2 else value2
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; MPL Extra: Composition
<details><summary>51148</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; max is a function that expects two int parameters and returns the value of the larger one. Two variables, population1 and population2, have already been defined and associated with int values. Write an expression (not a statement!) whose value is the larger of population1 and population2 by calling max.
<details><summary>answer:key:</summary>

```python
max(population1, population2)
```
</details></details>

### Chapter 6 Files and Exceptions
#### &nbsp;&nbsp;&nbsp;&nbsp; 6.1 Introduction to File Input and Output
<details><summary>51182</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Open the file hostdata.txt for reading.
<details><summary>answer:key:</summary>

```python
open('hostdata.txt', 'r')
```
</details></details>

<details><summary>51185</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write a statement to open the file yearsummary.txt in a way that erases any existing data in the file.
<details><summary>answer:key:</summary>

```python
open('yearsummary.txt', 'w')
```
</details></details>

<details><summary>51191</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a file named execution.log write the necessary code to add the line "Program Execution Successful" to the end of the file (add the statement on a new line).
<details><summary>answer:key:</summary>

```python
f = open('execution.log','a')
f.write("\nProgram Execution Successful")
```
</details></details>

<details><summary>51220</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a file object named output, associate it with a file named yearsummary.txt by opening the file for appending
<details><summary>answer:key:</summary>

```python
output = open('yearsummary.txt', 'a')
```
</details></details>

<details><summary>51221</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that corpdata is a file object used for reading data and that there is no more data to be read, write the necessary code to complete your use of this object.
<details><summary>answer:key:</summary>

```python
corpdata.close()
```
</details></details>

<details><summary>51222</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Use the file object output to write the string "3.14159" to a file called pi. Instructor Notes: Important: The filename has no extension. Also, include code to open the file before you write the string into the file. Do not add a newline character to the end of the string.
<details><summary>answer:key:</summary>

```python
output = open('pi', 'w')
output.write('3.14159')
```
</details></details>

<details><summary>51223</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Using the file object input, write code that read an integer from a file called rawdata into a variable datum (make sure you assign an integer value to datum). Open the file at the beginning of your code, and close it at the end. Instructor Notes: Important: the filename has no extension.
<details><summary>answer:key:</summary>

```python
f = open('rawdata', 'r')
datum = int(f.read())
f.close()
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 6.2 Using Loops to Process Files
<details><summary>51356</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A file named numbers.txt contains an unknown number of lines, each consisting of a single integer. Write some code that computes the sum of all these integers, and stores this sum in a variable name sum. Instructor Notes: Be sure to include code to open and close the file.
<details><summary>answer:key:</summary>

```python
sum = 0

f = open('numbers.txt', 'r')

for line in f:
	sum += int(line)
```
</details></details>

<details><summary>51358</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A file named data1.txt contains an unknown number of lines, each consisting of a single integer. Write some code that creates a file named data2.txt and copies all the lines of data1.txt to data2.txt. Instructor Notes: Be sure to include code to open and close both files.
<details><summary>answer:key:</summary>

```python
f1 = open('data1.txt', 'r')
f2 = open('data2.txt', 'w')

for line in f1:
	f2.write(line)
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 6.4 Exceptions
<details><summary>51362</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Two variables, x and y, supposedly hold strings of digits. Write code that converts these to integers and assigns a variable z the sum of these two integers. Make sure that if either x and y has bad data (that is, not a string of digits), z will be assigned the value of -1. Instructor Notes: Use a try/except statement.
<details><summary>answer:key:</summary>

```python
z = 0

try:
	z += int(x) + int(y)
except ValueError:
	z = -1
```
</details></details>

<details><summary>51363</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Two variables, num_boys and num_girls, hold the number of boys and girls that have registered for an elementary school. The variable budget holds the number of dollars that have been allocated to the school for the school year. Write code that prints out the per-student budget (dollar spent per student). If a division by zero error takes place, just print out the word "unavailable". Instructor Notes: Use a try/except statement.
<details><summary>answer:key:</summary>

```python
try:
	print(budget / (num_boys + num_girls))

except ZeroDivisionError:
	print('unavailable')
```
</details></details>

### Chapter 7 Lists and Tuples
<details><summary>51162</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write the definition of a function named sum_list that has one parameter, a list whose elements are of type int. The function returns the sum of the elements of the list as an int.
<details><summary>answer:key:</summary>

```python
def sum_list(list):
	sum = 0
	for value in list:
		sum += value
	return sum
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 7.2 Introduction to Lists
- initialization/creation  

<details><summary>51600</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write a statement that defines plist to be the empty list.
<details><summary>answer:key:</summary>

```python
plist = []
```
</details></details>

<details><summary>51601</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write a statement that defines plist as the list containing exactly these elements (in order): "spam", "eggs", "vikings" .
<details><summary>answer:key:</summary>

```python
plist = ['spam', 'eggs', 'vikings']
```
</details></details>

<details><summary>51194</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write a statement that defines the variable denominations, and associates it with a list consisting of the following six elements: 1, 5, 10, 25, 50, 100, in that order.
<details><summary>answer:key:</summary>

```python
denominations = [1, 5, 10, 25, 50, 100]
```
</details></details>

- indexing

<details><summary>51203</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that plist has been defined to be a list of 30 elements, add 5 to its last element.
<details><summary>answer:key:</summary>

```python
plist = []
```
</details></details>

<details><summary>51201</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Assume that a list of integers named salary_steps that contains exactly five elements has been defined. Write a statement that changes the value of the last element in the list to 160000.
<details><summary>answer:key:</summary>

```python
salary_steps[4] = 160000
```
</details></details>

<details><summary>51195</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a variable plist, that refers to a non-empty list, write an expression that refers to the first element of the list.
<details><summary>answer:key:</summary>

```python
plist[0]
```
</details></details>

<details><summary>51200</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Assume that salary_steps refers to a non-empty list, write a statement that assigns the value 30000 to the first element of this list.
<details><summary>answer:key:</summary>

```python
salary_steps[0] = 30000
```
</details></details>

<details><summary>51205</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that plist refers to a non-empty list ,write a statement that assigns the int -1 to the last element of the list
<details><summary>answer:key:</summary>

```python
plist[len(plist) - 1] = -1
```
</details></details>

- length and concatenation

<details><summary>51611</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that plist1 and plist2 both refer to lists, write an expression that evaluates to a list that is the concatenation of plist1 and plist2. Do not modify plist1 or plist2.
<details><summary>answer:key:</summary>

```python
plist1 + plist2
```
</details></details>

<details><summary>51602</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a list named play_list, write an expression whose value is the length of play_list.
<details><summary>answer:key:</summary>

```python
len(play_list)
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 7.3 List Slicing
<details><summary>51613</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that play_list has been defined to be a list, write an expression that evaluates to a new list containing the elements at index 0 through index 4 play_list. Do not modify play_list.
<details><summary>answer:key:</summary>

```python
play_list[0:5]
```
</details></details>

<details><summary>51615</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that k and j each refer to a non-negative int and that play_list has been defined to be a list with at least j elements, write an expression that evaluates to a new list containing all the elements from the one at index k through the one at index j-1 of list play_list . Do not modify play_list .
<details><summary>answer:key:</summary>

```python
play_list[k: j]
```
</details></details>

<details><summary>51618</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that worst_offenders has been defined as a list with at least 6 elements, write a statement that defines lesser_offenders to be a new list that contains all the elements from index 5 of worst_offenders and beyond. Do not modify worst_offenders.
<details><summary>answer:key:</summary>

```python
lesser_offenders = worst_offenders[5:]
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 7.4 Finding Items in Lists with the in Operator
<details><summary>51620</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that plist has been defined to be a list, write an expression that evaluates to True if 3 is an element of plist.
<details><summary>answer:key:</summary>

```python
3 in plist
```
</details></details>

<details><summary>51213</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given: a variable current_members that refers to a list, and a variable member_id that has been defined. Write some code that assigns True to a variable is_a_member if the value associated with member_id can be found in the list associated with current_members, but that otherwise assigns False to is_a_member. Use only current_members, member_id, and is_a_member.
<details><summary>answer:key:</summary>

```python
if member_id in current_members:
	is_a_member = True
else:
	is_a_member = False
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 7.5 List Methods and Useful Built-in Functions
<details><summary>51212</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that a refers to a list, write the necessary code to reverse the elements of the list.
<details><summary>answer:key:</summary>

```python
a.reverse()
```
</details></details>

<details><summary>51610</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that play_list has been defined to be a list, write a statement that sorts the list.
<details><summary>answer:key:</summary>

```python
play_list.sort()
```
</details></details>

<details><summary>51603</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a variable named plist that refers to a list, write a statement that adds another element, 5 to the end of the list.
<details><summary>answer:key:</summary>

```python
plist.append(5)
```
</details></details>

<details><summary>51609</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that k refers to a non-negative int and that alist has been defined to be a list with at least k+1 elements, write a statement that removes the element at index k.
<details><summary>answer:key:</summary>

```python
alist.remove(alist[k])
```
</details></details>

<details><summary>51607</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that alist has been defined to be a non-empty list (that is with at least one element), write a statement that removes its first element.
<details><summary>answer:key:</summary>

```python
alist.remove(alist[0])
```
</details></details>

<details><summary>51275</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given the lists list1 and list2 that are of the same length, create a new list consisting of the first element of list1 followed by the first element of list2, followed by the second element of list1, followed by the second element of list2, and so on (in other words the new list should consist of alternating elements of list1 and list2). For example, if list1 contained [1, 2, 3] and list2 contained [4, 5, 6], then the new list should contain [1, 4, 2, 5, 3, 6]. Associate the new list with the variable list3.
<details><summary>answer:key:</summary>

```python
index = 0
list3 = []
while index < len(list1):
	list3.append(list1[index])
	list3.append(list2[index])

	index += 1
```
</details></details>

<details><summary>51288</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; In the following sequence, each number (except the first two) is the sum of the previous two number: 0, 1, 1, 2, 3, 5, 8, 13, .... This sequence is known as the Fibonacci sequence. Given the positive integer n create a list consisting of the portion of the Fibonacci sequence less than or equal to n. For example, if n is 6, then the list would be [0, 1, 1, 2, 3, 5] and if n is 1, then the list would be [0, 1, 1]. Associate the list with the variable fib.
<details><summary>answer:key:</summary>

```python
fib = [0, 1]

index = 1

while fib[index] + fib[index - 1] <= n:
	fib.append(fib[index] + fib[index - 1])

	index += 1
```
</details></details>

<details><summary>51295</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given the lists, lst1 and lst2, create a new sorted list consisting of all the elements of lst1 that also appears in lst2. For example, if lst1 is [4, 3, 2, 6, 2] and lst2 is [1, 2, 4], then the new list would be [2, 2, 4]. Note that duplicate elements in lst1 that appear in lst2 are also duplicated in the new list. Associate the new list with the variable new_list, and don't forget to sort the new list.
<details><summary>answer:key:</summary>

```python
new_list = []
for val1 in lst1:
	for val2 in lst2:
		if val1 == val2:
			new_list.append(val1)
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 7.7 Processing Lists
<details><summary>51210</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a variable temps that refers to a list, all of whose elements refer to values of type float, representing temperature data, compute the average temperature and assign it to a variable named avg_temp. Besides temps and avg_temp, you may use two other variables -- k and total.
<details><summary>answer:key:</summary>

```python
k = 0
total = 0

while k < len(temps):
	total += temps[k]

	k += 1

avg_temp = total / len(temps)
```
</details></details>

<details><summary>51219</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A list named parking_tickets has been defined to be the number of parking tickets given out by the city police each day since the beginning of the current year. (Thus, the first element of the list contains the number of tickets given on January 1; the last element contains the number of tickets given today.) Write some code that associates most_tickets with the largest value found in parking_tickets. You may, if you wish, use one additional variable, k.
<details><summary>answer:key:</summary>

```python
most_tickets = 0

for k in parking_tickets:
	if most_tickets < k:
		most_tickets = k
```
</details></details>

<details><summary>51263</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Associate the sum of the non-negative values in the list numbers with the variable sum.
<details><summary>answer:key:</summary>

```python
sum = 0

for value in numbers:
	if value > 0:
		sum += value
```
</details></details>

<details><summary>51150</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Assume that print_list is a function that expects one parameter, a list. The function prints the contents of the list; it does not return a value. Assume that inventory is a list, each of whose elements is an int. Write a statement that prints the contents of the list inventory by calling the function print_list.
<details><summary>answer:key:</summary>

```python
print_list(inventory)
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 7.9 Tuples
<details><summary>51700</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write a statement that associates t with the empty tuple.
<details><summary>answer:key:</summary>

```python
t = ()
```
</details></details>

<details><summary>51701</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write a statement that associates t with a tuple that contains the following elements: 42, 56, 7 .
<details><summary>answer:key:</summary>

```python
t = (42, 56, 7)
```
</details></details>

<details><summary>51702</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that t has already been defined and refers to a tuple, write an expression whose value is the tuple's length.
<details><summary>answer:key:</summary>

```python
len(t)
```
</details></details>

<details><summary>51703</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression that evaluates to the value of the first element of the tuple that t refers to.
<details><summary>answer:key:</summary>

```python
t[0]
```
</details></details>

<details><summary>51704</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that t refers to a tuple, write a statement that assigns the value of its first element to k.
<details><summary>answer:key:</summary>

```python
k = t[0]
```
</details></details>

<details><summary>51707</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that play_list has been defined and refers to a list, write a statement that associates t with a tuple containing the same elements as play_list.
<details><summary>answer:key:</summary>

```python
t = tuple(play_list)
```
</details></details>

<details><summary>51007</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a variable t that is associated with a tuple whose elements are numbers, write some statements that use a while loop to count the number of times the first element of the tuple appears in the rest of the tuple, and associate that number with the variable repeats. Thus if the tuple contains (1,6,5,7,1,3,4,1), then repeats would be assigned the value 2 because after the first "1" there are two more "1"s.
<details><summary>answer:key:</summary>

```python
repeats = 0
if len(t) > 0:
	first = t[0]

	index = 1

	while index < len(t):
		if t[index] == first:
			repeats += 1

		index += 1
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; MPL Extra: more list creation
<details><summary>51262</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given the list my_list containing integers, create a list consisting of all the even elements of my_list. Associate the new list with the variable new_list.
<details><summary>answer:key:</summary>

```python
new_list = []

for value in my_list:
	if value % 2 == 0:
		new_list.append(value)
```
</details></details>

### Chapter 8 More About Strings
#### &nbsp;&nbsp;&nbsp;&nbsp; 8.1 Basic String Operations
<details><summary>51760</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the character at index 3 of the str associated with s.
<details><summary>answer:key:</summary>

```python
s[3]
```
</details></details>

<details><summary>51761</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the last character in the str associated with s.
<details><summary>answer:key:</summary>

```python
s[len(s) - 1]
```
</details></details>

<details><summary>51762</summary>
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the str that consists of the second to last character of the str associated with s.
<details><summary>answer:key:</summary>

```python
s[len(s) - 2]
```
</details></details>

<details><summary>51763</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the str that consists of the third to last character of the str associated with s.
<details><summary>answer:key:</summary>

```python
s[-3]
```
</details></details>

<details><summary>51754</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression that is the concatenation of the strings "Hello" and "World".
<details><summary>answer:key:</summary>

```python
'Hello' + 'World'
```
</details></details>

<details><summary>51838</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a String variable address, write a String expression consisting of the string "http://" concatenated with the variable's String value. So, if the variable refers to "www.turingscraft.com", the value of the expression would be "http://www.turingscraft.com".
<details><summary>answer:key:</summary>

```python
"http://" + address
```
</details></details>

<details><summary>51839</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression that concatenates the String variable suffix onto the end of the String variable prefix .
<details><summary>answer:key:</summary>

```python
prefix + suffix
```
</details></details>

<details><summary>51755</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression that is the concatenation of the str associated with s1 and that associated with the str s2.
<details><summary>answer:key:</summary>

```python
s1 + s2
```
</details></details>

<details><summary>51869</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a variable word that has been assigned a string value, write a string expression that parenthesizes the value of word. So, if word contains "sadly", the value of the expression would be the string "(sadly)"
<details><summary>answer:key:</summary>

```python
'(' + word + ')'
```
</details></details>

<details><summary>51756</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the concatenation of the three str values associated with name1, name2, and name3, separated by commas. So if name1, name2, and name3, were (respectively) "Neville", "Dean", and "Seamus", your expression's value would be "Neville,Dean,Seamus".
<details><summary>answer:key:</summary>

```python
name1 + ',' + name2 + ',' + name3
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 8.2 String Slicing
<details><summary>51764</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the str that consists of the first four characters of the str associated with s.
<details><summary>answer:key:</summary>

```python
s[:4]
```
</details></details>

<details><summary>51765</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the str that consists of the second through fifth characters of the str associated with s.
<details><summary>answer:key:</summary>

```python
s[1:5]
```
</details></details>

<details><summary>51771</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the str consisting of all the characters (starting with the sixth) of the str associated with s.
<details><summary>answer:key:</summary>

```python
s[5:]
```
</details></details>

<details><summary>51851</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Assume that name is a variable of type String that has been assigned a value. Write an expression whose value is a String containing the first character of the value of name. So if the value of name were "Smith" the expression's value would be "S".
<details><summary>answer:key:</summary>

```python
name[0]
```
</details></details>

<details><summary>51772</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given that s refers to a string, write an expression that evaluates to a string that is a substring of s and that consists of all the characters of s from its start through its ninth character.
<details><summary>answer:key:</summary>

```python
s[:9]
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; 8.3 Testing, Searching, and Manipulating Strings
<details><summary>51757</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression that evaluates to True if the str associated with s starts with "p".
<details><summary>answer:key:</summary>

```python
s[0] == 'p'
```
</details></details>

<details><summary>51767</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is True if all the letters in the str associated with s are upper case.
<details><summary>answer:key:</summary>

```python
s.isupper()
```
</details></details>

<details><summary>51758</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression that returns False if the str associated with s begins with "ecto".
<details><summary>answer:key:</summary>

```python
s[:4] != 'ecto'
```
</details></details>

<details><summary>51759</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression that returns True if the str associated with s ends with "ism".
<details><summary>answer:key:</summary>

```python
s[-3:] == 'ism'
```
</details></details>

<details><summary>51766</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is True if all the letters in the str associated with s are all lower case.
<details><summary>answer:key:</summary>

```python
s.islower()
```
</details></details>

<details><summary>51769</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a variable s associated with a str, write an expression whose value is a str that is identical except that all the letters in it are upper-case. Thus, if the str associated with s were "McGraw15", the value of the expression would be "MCGRAW15".
<details><summary>answer:key:</summary>

```python
s.upper()
```
</details></details>

<details><summary>51770</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the same as the str associated with s but with all lower caseletters. Thus, if the str associated with s were "McGraw15", the value of the expression would be "mcgraw15".
<details><summary>answer:key:</summary>

```python
s.lower()
```
</details></details>

<details><summary>51773</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given variables first and last, each of which is associated with a str, representing a first and a last name, respectively. Write an expression whose value is a str that is a full name of the form "Last, First". So, if first were associated with "alan" and last with "turing", then your expression would be "Turing,Alan". (Note the capitalization! Note: no spaces!) And if first and last were "Florean" and "fortescue" respectively, then your expression's value would be "Fortescue,Florean".
<details><summary>answer:key:</summary>

```python
last[0].upper() + last[1:].lower() + ',' + first[0].upper() + first[1:].lower()
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; MPL Extra: Loops and Strings

<details><summary>51271</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given the strings s1 and s2 that are of the same length, create a new string consisting of the first character of s1 followed by the first character of s2, followed by the second character of s1, followed by the second character of s2, and so on (in other words the new string should consist of alternating characters of s1 and s2). For example, if s1 contained "hello" and s2 contained "world", then the new string should contain "hweolrllod". Associate the new string with the variable s3.
<details><summary>answer:key:</summary>

```python
s3 = ''
index = 0

while index < len(s1):
	s3 += s1[index] + s2[index]

	index += 1
```
</details></details>

<details><summary>51272</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given the strings s1 and s2 that are of the same length, create a new string consisting of the last character of s1 followed by the last character of s2, followed by the second to last character of s1, followed by the second to last character of s2, and so on (in other words the new string should consist of alternating characters of the reverse of s1 and s2). For example, if s1 contained hello" and s2 contained "world", then the new string should contain "odlllreohw". Assign the new string to the variable s3.
<details><summary>answer:key:</summary>

```python
s3 = ''
index = len(s1) - 1

while index >= 0:
	s3 += s1[index] + s2[index]

	index -= 1
```
</details></details>

<details><summary>51273</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given the strings s1 and s2, not necessarily of the same length, create a new string consisting of alternating characters of s1 and s2 (that is, the first character of s1 followed by the first character of s2, followed by the second character of s1, followed by the second character of s2, and so on. Once the end of either string is reached, no additional characters are added. For example, if s1 contained "abc" and s2 contained "uvwxyz", then the new string should contain "aubvcw". Assign the new string to the variable s3.
<details><summary>answer:key:</summary>

```python
s3 = ''

len1 = len(s1)
len2 = len(s2)

length = len1 if len1 < len2 else len2

index = 0

while index < length:
	s3 += s1[index] + s2[index]

	index += 1
```
</details></details>

<details><summary>51274</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given the strings s1 and s2, not necessarily of the same length, create a new string consisting of alternating characters of s1 and s2 (that is, the first character of s1 followed by the first character of s2, followed by the second character of s1, followed by the second character of s2, and so on. Once the end of either string is reached, the remainder of the longer string is added to the end of the new string. For example, if s1 contained "abc" and s2 contained "uvwxyz", then the new string should contain "aubvcwxyz". Associate the new string with the variable s3.
<details><summary>answer:key:</summary>

```python
s3 = ''

len1 = len(s1)
len2 = len(s2)

length = len1 if len1 < len2 else len2

index = 0

while index < length:
	s3 += s1[index] + s2[index]

	index += 1

s3 += s1[length: ] if len1 > len2 else s2[length: ]
```
</details></details>

<details><summary>51279</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Assign True to the variable has_dups if the string s1 has any duplicate character (that is if any character appears more than once) and False otherwise
<details><summary>answer:key:</summary>

```python
has_dups = False

s2 = ''
for value in s1:
	if value not in s2:
		s2 += value
	else:
		has_dups = True
		break
```
</details></details>

<details><summary>51006</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a variable t that is associated with a tuple whose elements are strings, write some statements that use a while loop to count the number of tuple elements that are 4-character strings and associate that number with the variable four_letter_word_count.
<details><summary>answer:key:</summary>

```python
four_letter_word_count = 0
index = 0

while index < len(t):
	if len(t[index]) == 4:
		four_letter_word_count += 1

	index += 1
```
</details></details>

<details><summary>51002</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a variable s that is associated with the empty string, write some statements that use a while loop to associate s with a string consisting of exactly 777 asterisks*
<details><summary>answer:key:</summary>

```python
count = 0

while count < 777:
	s += '*'

	count += 1
```
</details></details>

<details><summary>51003</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a variable n that is associated with a positive integer and a variable s that is associated with the empty string, write some statements that use a while loop to associate s with a string consisting of exactly n asterisks* . (So if n were associated with 6 then s would, in the end, be associated with "******" .
<details><summary>answer:key:</summary>

```python
index = 0

while index < n:
	s += '*'

	index += 1
```
</details></details>

<details><summary>51004</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a variable n that is associated with a positive integer and a variable s that is associated with the empty string, write some statements that use a while loop to associate s with a string consisting of exactly 2n asterisks * . (So if n were associated with 4 then s would, in the end, be associated with "********" .
<details><summary>answer:key:</summary>

```python
index = 0

while index < n:
	s += '*' * 2

	index += 1
```
</details></details>

<details><summary>51005</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Given a variable s that is associated with non-empty string, write some statements that use a while loop to associate a variable vowel_count with the number of lower-case vowels ("a","e","i","o","u") in the string .
<details><summary>answer:key:</summary>

```python
vowel_count = 0

index = 0

while index < len(s):
	if s[index] in ("a","e","i","o","u"):
		vowel_count += 1

	index += 1
```
</details></details>

#### &nbsp;&nbsp;&nbsp;&nbsp; MPL Extra: String Conversions
<details><summary>51750</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the result of converting the int value 42 to a str (consisting of the digit 4 followed by the digit 2).
<details><summary>answer:key:</summary>

```python
str(42)
```
</details></details>

<details><summary>51751</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the result of converting the int value associated with x to a str. So if 582 was the int associated with x you would be converting it to the str "582".
<details><summary>answer:key:</summary>

```python
str(x)
```
</details></details>

<details><summary>51752</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the result of converting the str value associated with s to an int value. So if s were associated with "41" then the resulting int would be 41.
<details><summary>answer:key:</summary>

```python
int(s)
```
</details></details>

<details><summary>51753</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write an expression whose value is the arithmetic sum of the int associated with x, and the all-digit str associated with s. (Hint: you will need to convert the str to an int.)
<details><summary>answer:key:</summary>

```python
x + int(s)
```
</details></details>

<details><summary>51026</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Write a statement to set the value of the variable popStr to a string representation of the value referenced by the variable pop.
<details><summary>answer:key:</summary>

```python
popStr = str(pop)
```
</details></details>

<details><summary>51024</summary>

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Assume the variable date has been set to a string value of the form mm/dd/yyyy, for example 09/08/2010. (Actual numbers would appear in the string.) Write a statement to assign to a variable named dayStr the characters in date that contain the day. Then set a variable day to the integer value corresponding to the two digits in dayStr.
<details><summary>answer:key:</summary>

```python
dayStr = date[3: 5]
day = int(dayStr)
```
</details></details>
