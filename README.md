# Word Position Finder 

A Python program that searches for a target word in a multiline text and reports the line number and word position of every occurrence.

## Features 

- Case-insensitive word searching
- Punctuation removal
- Multiline text processing
- Reports all matching word positions.
- Uses a Python class.

## Example 

If the target word is `Iran`:
```text 
Iran signed an agreement. 
The agreement concerned Iran and several other countries. 
``` 

The program may return: 

``` text 
Line number: 1 <<>> Word number: 1 
Line number: 2 <<>> Word number: 4 
```

## How to run 

1. Open `word_position_finder.ipynb` in Jupyter Notebook. 
2. Run the cell containing the text.
3. Run the cell containing the `WordFinder` class.
4. Run the final cell.
5. Enter the target word when prompted.

## Technologies Used 

- Python
- Jupyter Notebook
- Python `string` module

## Project Structure  

```text
word_position_finder/
├── word_position_finder.ipynb
├── README.md
└── .gitignore
``` 

## Future Improvements 

- Read text from an external file
- Search for several words at once
- Preserve apostrophes inside words
- Add automated tests
- Create a graphical user interface
- Export results to a text or a CSV file

## Current Status

This project is under development. Its code, class names, methods and documentation may be improved in future versions. 