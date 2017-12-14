# Starting Out with Python


### MPL Warmup

### Chapter 1 Introduction to Computers and Programming

### Chapter 2 Input, Processing, and Output

### Chapter 3 Decision Structures and Boolean Logic

### Chapter 4 Repetition Structures

### Chapter 5 Functions

### Chapter 6 Files and Exceptions

### Chapter 7 Lists and Tuples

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
