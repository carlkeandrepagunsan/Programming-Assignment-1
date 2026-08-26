# Programming-Assignment-1
**Carl Keandre Pagunsan | 2ECE-C** <br>
The repository contains the Programming Assignment 1 for the ECE2112 or Advanced Computer Programming and Algorithms Class.
The objectives of the assignment were to:
1. show the ability to use basic Python functions, operators, and string operations;
2. manipulate strings using indexing, slicing, and built-in string methods;
3. apply sequence unpacking to manipulate the elements of a list; and
4. construct simple Python functions that return a specified results.
# A. Word Rotation Problem
The problem involves creating a function that accepts a non-empty string, then moves the first letter of the string to the end while keeping all other characters in their original place and keeping the capitalization of all characters.

In the code, no functions were used; only string slicing and concatenation.
```python
# Word Rotation Problem

def rotate_word(word):
    # word [1:] takes every letter except the first one, while [:1] takes only the first character. the letter is attached using +.
    return word[1:] + word[:1]
```
```return word[1:]``` returns all letters after the first one, while ``` + word[:1]``` returns only the first letter and then attaches it to the end of the word.
# B. Username Builder Problem
The task is to create a function that accepts two strings, then:
1. converts all letters to lowercase;
2. removes all spaces from both first and last name; then
3. joins both names with a period (.) in the middle.

**Functions Used**  
```lower()``` when attached with a '.' to a string changes all the letters in that string to lowercase.  

```replace()``` can be used to remove spaces by specifying the parameters to this: ```(" ", "")```     

The first and last names were then concatenated using the '+' operator with the '.' in the middle to separate them.  
```python
# Username Builder Problem

def make_username(first_name, last_name):
    # lower() method attached with the dot operator to change all letters to lowercase.
    first_name = first_name.lower()
    last_name = last_name.lower()
    # replace() method with the parameters (" ", "") removes all spaces in the string if there are any.
    first_name = first_name.replace(" ", "")
    last_name = last_name.replace(" ", "")

    #uses + to concatenate the final first name and last name while also placing a . in between.
    return first_name + "." + last_name
```
# C. Bookend Swap Problem
The problem asks to make a function that accepts a list containing at least two elements, unpacking them into three variables, and then using those to return a new list in which the first and last elements are swapped while preserving the elements in the middle.

The code used the required sequence unpacking in order to separate the list into three variables:
```python
def swap_bookends(items):
    first, *middle, last = items
```
Then, the list was returned in reverse order first by using [] to turn the first and last variables into single element lists (as python does not like mixing lists and strings), then returning them by using the ```return``` statement to show the list in the reversed order.
```python
#Bookend Swap Problem

def swap_bookends(items):
    #takes specifically the first element of the list, then all of the elements in between using *, then the last element.
    first, *middle, last = items
    #Swaps the last element and first element while using [] to turn both first and last into single-element lists-
    #as Python does not allow concatenation of strings and lists at the same time.
    return [last] + middle + [first]
```
Thank you for reading!

**VERSION HISTORY**  
August 27, 2026 - README File created
