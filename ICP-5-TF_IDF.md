### Student Info:
* **Github:** [GitHub Link](https://github.com/Alshaikh1abbas/CS5560-KDM)
* **Name:** Abbas Alshaikh
* **Class ID:** 2

## Requirements:
**Create a Spark project, to perform the data analysis on the given data file.**

1. Generate the output (changesor transformations in the data) manually when the following tasks are applied on the input text. Show your output in details. 
* a.Find out the top TF-IDF words for the above input.
* b.Find out the top TF-IDF words for the lemmatized input
* c.Find out the top TF-IDF words for the n-gram based input.

2. Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words.
* a.Try without NLP
* b.Try with Lemmatization
* c.Try with NGrams

3. Compare the results from (a) , (b) and (c












## Workflow:
1. import json file from stanfordcorenlp folder. 
2. Creating a Pycharm Project named as "ICP4".
3. Run command prompt in the same folder.
4. Used this sentence as a simple example to run the code (from file "NewsFile.txt")
> New York A strange message with a stacked on top of another mysteriously popped up on Samsung Galaxy devices this week.
4. Implement codes.
5. Finally, created wiki report and take screenshot.

-------------------------------------------

## Implementation

**Source Code.py**
[Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_4/ICP4.py)

**NewsFile.txt**
[Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_4/NewsFile.txt)

**Output results file AS .ipynb**
[Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_4/ICP4.ipynb)

Screenshot for results:
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_4/screenshot.png)

**All other files:** [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/tree/master/ICP_4)

## Evaluation & Discussion:
First, I faced issue installing sparks with python then i had to install python 2.4.17 to get it works.
and second I had problem connecting to the server so i googled for solution and it worked fine , the issue was said space is not enough but i managed to solve them very quick. Also, and my laptop has some issues. however, the 3 transformations and 3 actions were performed successfully.

## Conclusion:
In conclusion, I was able to do assignment 4 with some help from google & youtube :) and my classmate.
And I learned how to modify texts using Python. However, this ICP 4 was extremely hard to apply even with helps.