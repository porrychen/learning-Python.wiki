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
#### &nbsp;&nbsp;&nbsp;&nbsp; MPL Extra: String Conversions
