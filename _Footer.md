# Array of Multiples 

Create a function that takes two numbers as arguments (num, length) and returns an array of multiples of num until the array length reaches length.

### Examples

ArrayOfMultiples(7, 5) ➞ [7, 14, 21, 28, 35] 
ArrayOfMultiples(12, 10) ➞ [12, 24, 36, 48, 60, 72, 84, 96, 108, 120]


***


# Return the Index of All Capital Letters

Create a function that takes a single string as an argument and returns an ordered array containing the indices of all capital letters in the string.

### Examples

IndexOfCapitals("eQuINoX") ➞ [1, 3, 4, 6]

IndexOfCapitals("determine") ➞ []

IndexOfCapitals("STRIKE") ➞ [0, 1, 2, 3, 4, 5]

IndexOfCapitals("sUn") ➞ [1]


***

# Return the Middle Character(s) of a String

Create a function that takes a string and returns the middle character(s). If the word's length is odd, return the middle character. If the word's length is even, return the middle two characters.

### Examples

GetMiddle("testing") ➞ "t"

GetMiddle("middle") ➞ "dd"

***

# Check if a Number is a Palindrome

Create a function that returns true if a number is a palindrome.

### Examples

IsPalindrome(838) ➞ true

IsPalindrome(4433) ➞ false

IsPalindrome(443344) ➞ true


***

# Largest Gap

Given an array of integers, return the largest gap between elements of the sorted version of that array.

### Examples

LargestGap(new int[] { 9, 4, 26, 26, 0, 0, 5, 20, 6, 25, 5 }) 
// After sorting get { 0, 0, 4, 5, 5, 6, 9, 20, 25, 26, 26 }
// Largest gap of 11 between 9 and 20

LargestGap(new int[] { 14, 13, 7, 1, 4, 12, 3, 7, 7, 12, 11, 5, 7 }) 
// After sorting get { 1, 3, 4, 5, 7, 7, 7, 7, 11, 12, 12, 13, 14 }
// Largest gap of 4 between 7 and 11

LargestGap(new int[] { 13, 3, 8, 5, 5, 2, 13, 6, 14, 2, 11, 4, 10, 8, 1, 9 }) 
// After sorting get { 1, 2, 2, 3, 4, 5, 5, 6, 8, 8, 9, 10, 11, 13, 13, 14 }
// Largest gap of 2 between 6 and 8
