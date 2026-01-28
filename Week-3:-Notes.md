# Part 1 If/Else and Switches
## PowerShell if/else and switches

***

<img width="982" height="446" alt="image" src="https://github.com/user-attachments/assets/89750a8a-bc67-4266-8201-c5c0ae2c403d" />

***
<img width="888" height="431" alt="image" src="https://github.com/user-attachments/assets/e2484442-b6e9-43f7-866d-6f85ea6337c5" />

***

### Student Notes
* if/else has parts of the os as well
* os redirects the input to the output

## PowerShell checking empty/null

***

<img width="894" height="464" alt="image" src="https://github.com/user-attachments/assets/06db55f3-471e-455a-9d9f-f679a9d4095c" />

***

### Student Notes
* You can chck if something is null with get null

## String Comparisons with -like

<img width="970" height="398" alt="image" src="https://github.com/user-attachments/assets/51678e46-6b1a-4fb1-9f0a-13967d625a60" />

***

### Student Notes
* like and ilike are the same
* it can be case sensitive though

## Wildcard Characters
* "*" - Match zero or more characters
> a* matches aA, ag, and Apple

> a* doesn't match banana

* ? - Match one character in that position

> ?n matches an, in, and on

> ?n doesn't match ran

* `* - Match any character as a literal (not a wildcard character)
> 12`*4 matches 12*4
> 12`*4 doesn't match 1234

* [ ] - Match a range of characters

> [a-l]ook matches book, cook, and look

> [a-l]ook doesn't match took

* [ ] - Match specific characters

> [bc]ook matches book and cook

> [bc]ook doesn't match hook

### Student Notes
* * is not a regular character
* wild card characters can be used with things such as like

## Regex & -match & Contains
* -match checks if string contains regex:
> 'book' -match 'oo’ => returns true

* contains checks if a value is in a collection

### Student Notes
* more advanced
* look for patterns beyond our abilities
* "regular expressions"
* a digit that repeats itself more than two times (3-4 times)
* contain looks into an array

# Part 2: Arrays
## Array Initialization and Count
* @ sign is used to define arrays and collections
* Count gives number of elements

***

<img width="625" height="385" alt="image" src="https://github.com/user-attachments/assets/baf64226-0b4e-4899-976d-fc7c770fae86" />

***

### Student Notes
* can initialize using commas

## Array Access

***

<img width="945" height="342" alt="image" src="https://github.com/user-attachments/assets/8b576aef-b0aa-4e2c-9edb-76ed47f5b37a" />

***
<img width="690" height="398" alt="image" src="https://github.com/user-attachments/assets/f6ebe820-ee19-4fe6-907e-fd55817bfa58" />

***

<img width="961" height="466" alt="image" src="https://github.com/user-attachments/assets/a389e6c1-a276-499c-be8d-ab2558292f2e" />

***

### Student Notes
* can happen in different ways in PowerShell

## Array Access and Update

***

<img width="715" height="289" alt="image" src="https://github.com/user-attachments/assets/3a60ef3f-7f10-44ba-bbf4-12493f3d175c" />

***

### Student Notes
* You can update items
* Arrays are list objects in PowerShell

## Array –join, -contains, -in

***

<img width="858" height="407" alt="image" src="https://github.com/user-attachments/assets/8c34a68b-fe8f-4971-ba93-699fe87e9182" />

***

### Student Notes
* -join '-' will list conect a list using dashes
* Whenever the $ and () pop up, everything inside the brackets runs first. (PEMDAS)
* PowerShell tries to understand you
* cmdlet returns an object list of objects (from week 2 notes)


## [pscustomobject]

***

<img width="684" height="483" alt="image" src="https://github.com/user-attachments/assets/163ede22-4b42-441f-a30e-535f9aa8cc97" />

***


# Part 3: Funtions
## Function Definition

***

<img width="1000" height="495" alt="image" src="https://github.com/user-attachments/assets/b2092f57-1392-4b21-b10a-b76bb947d1f2" />

***

### Student Notes
* splits the given text from the line break

## Function Call 

***

<img width="984" height="487" alt="image" src="https://github.com/user-attachments/assets/d6961f40-330b-42ab-904d-57dd882078a5" />

***

## Dot notation
* Helps call functions from other script files
* After dot notation, the functions in the other script files can be used in the current script file.