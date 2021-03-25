## Markdown hacks:
##### This serves as quick guide to editing markdown file. For a more comprehensive guide, do check out [Daring fireball](https://daringfireball.net/projects/markdown/) by John Gruber.


##### Another quick guide [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#) by Adam Pritchard.

#### **Note:** This is only applicable for markdown files.



## Table of Contents

- Heading
- Bold Text
- Italicized Text
- Strike Through
- Bulleted Lists
- Numbered Lists
- Links
- Code Snippets Highlighting 
- Line breaks
- Indented Blocks
- Table
- Generating Table of Contents


## Heading
```
# Heading 1
## Heading 2
## Heading 3
### Heading 4
#### Heading 5
```

# Heading 1
## Heading 2
## Heading 3
### Heading 4
#### Heading 5


## Bold Text
```
In order to have **bold** text encapsulate the **text** in double **asterisks**.

In order to combine the two, encapsulate the text in **double asterisk and _underscore_**
```

In order to have **bold** text encapsulate the **text** in double **asterisks**.

In order to combine the two, encapsulate the text in **double asterisk and _underscore_**


## Italicized Text
```
In order to display *Italicized text* encapsulate the text in single *asterisks*
```


In order to display *Italicized text* encapsulate the text in single *asterisks*


## Strike Through
```To ~~strike through~~ text encapsulate the text with double tildes.```

To ~~strike through~~ text encapsulate the text with double tildes.


## Bulleted Lists
```* To display bulleted list
* Type single asterisk and then a space
* This displays list of items
```

* To display bulleted list
* Type single asterisk and then a space
* This displays list of items


## Numbered Lists
```
1. To display numbered list
2. Type in the number followed by a period
3. This displays a numbered list of items
```


1. To display numbered list
2. Type in the number followed by a period
3. This displays a numbered list of items


## Links
```
To embed links into text, write the text inside square braces and the copied link inside parentheses. For example:
* The link to [Google](https://www.google.com/)
* The link to [Github](https://github.com/)

Also using angular braces around URL will display as links.
For example: 
<https://github.com/>
```


To embed links into text, write the text inside square braces and the copied link inside parentheses. For example:
* The link to [Google](https://www.google.com/)
* The link to [Github](https://github.com/)

Also using angular braces around URL will display as links.
For example: 
<https://github.com/>


## Code Snippets Highlighting
For pasting code snippets and syntax highlighting

``` python
num = int(input("Enter a number: "))
pow = int(input("Enter the power: "))

def NumberPowered(number, power):
  answer = number ** power
  print(f"The number {number} raised to the power {power} equals: {answer}")

NumberPowered(num, pow)
```

**Note:** If language is not mentioned then there is no syntax highlighting

```
num = int(input("Enter a number: "))
pow = int(input("Enter the power: "))

def NumberPowered(number, power):
  answer = number ** power
  print(f"The number {number} raised to the power {power} equals: {answer}")

NumberPowered(num, pow)
```


## Line breaks
```
To demonstrate line break in mark down files

We need to leave blank lines by pressing enter twice.
```


To demonstrate line break in mark down files

We need to leave blank lines by pressing enter twice.


## Indented Blocks
```
To use an indented block we need '>' symbol

> This is an indented block
>> This is another indented block
```


To use an indented block we need '>' symbol

> This is an indented block
>> This is another indented block



## Table
```
Column1 | Column2 | Column3
--- | --- | ---
1 | 2 | 3
4 | 5 | 6
```


Column1 | Column2 | Column3
--- | --- | ---
1 | 2 | 3
4 | 5 | 6


```
#### colons can be used for text alignment

| Column1 | Column2   | Column3 |
| :----   | :----:| ----:|
| 1  | 2 | 3 |
| *Italics*  | **Bold**| [Github](https://www.google.com/)|
```


#### colons can be used for text alignment

| Column1 | Column2   | Column3 |
| :----   | :----:| ----:|
| 1  | 2 | 3 |
| *Italics*  | **Bold**| [Github](https://www.google.com/)|



## Generating Table of Contents
```
# Table of Contents

- [Markdown hacks](#heading)
  * [sub-heading](#sub-heading)
    + [Sub-sub-heading](#sub-sub-heading)

- [Table of Content](#heading-1)
  * [sub-heading](#sub-heading-1)
    + [Sub-sub-heading](#sub-su-heading-1)



## Markdown hacks

This is an h1 heading

## Table of Contents

This is  h2 heading
```


# Table of Contents

- [Markdown hacks](#heading)
  * [sub-heading](#sub-heading)
    + [Sub-sub-heading](#sub-sub-heading)

- [Table of Content](#heading-1)
  * [sub-heading](#sub-heading-1)
    + [Sub-sub-heading](#sub-sub-heading-1)



## Markdown hacks

This is an h1 heading

## Table of Contents

This is  h2 heading

