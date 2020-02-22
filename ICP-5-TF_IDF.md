### Student Info:
* **Github:** [GitHub Link](https://github.com/Alshaikh1abbas/CS5560-KDM)
* **Name:** Abbas Alshaikh
* **Class ID:** 2

## Requirements:
1. Generate the output (changesor transformations in the data) manually when the following tasks are applied on the input text. Show your output in details. 
* a.Find out the top TF-IDF words for the above input.
* b.Find out the top TF-IDF words for the lemmatized input
* c.Find out the top TF-IDF words for the n-gram based input.

2. Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words.
* a.Try without NLP
* b.Try with Lemmatization
* c.Try with NGrams

3. Compare the results from (a) , (b) and (c


### Workflow:
1. Creating a Pycharm Project named as "ICP5". 
2. 
3. Run command prompt in the same folder.
4. 
4. Implement codes.
5. Finally, created wiki report and take screenshot.

-------------------------------------------

# Implementation & Solutions:

### Input:
* Doc#1: The dog saw John in the park
* Doc#2: The little bear saw the fine fat trout in the rocky brook.
* Doc#3: The dog started chasing John.
* Doc#4: The little bear caught a fish in the rocky brook.

## Task 1:
### A. Find out the top TF-IDF words for the above input.<br>
(started, [0, 0, .6021, 0])<br>
(chasing, [0, 0, .6021, 0])<br>
(park, [.3010, 0, 0, 0])<br>
(caught, [0, 0, 0, .3010])<br>
(a, [0, 0, 0, .3010])<br>
(fish, [0, 0, 0, .3010])<br>
(fine, [0, .1249, 0, 0])<br>
(fat, [0, .1249, 0, 0])<br>
(trout, [0, .1249, 0, 0])<br><br>


### B. Find out the top TF-IDF words for the lemmatized input<br><br>
(start, [0, 0, .6021, 0])<br>
(chase, [0, 0, .6021, 0])<br>
(park, [.3010, 0, 0, 0])<br>
(catch, [0, 0, 0, .3010])<br>
(a, [0, 0, 0, .3010])<br>
(fish, [0, 0, 0, .3010])<br>
(fine, [0, .1249, 0, 0])<br>
(fat, [0, .1249, 0, 0])<br>
(trout, [0, .1249, 0, 0])<br><br>


### C. Find out the top TF-IDF words for the n-gram based input.<br>
(started, [0, 0, .6021, 0])<br>
(chasing, [0, 0, .6021, 0])<br>
(caught, [0, 0, 0, .4260])<br>
(a, [0, 0, 0, .4260])<br>
(fish, [0, 0, 0, .4260])<br>
(fine, [0, .2041, 0, 0])<br>
(fat, [0, .2041, 0, 0])<br>
(trout, [0, .2041, 0, 0])<br>
(park, [.1249, 0, 0, 0])<br><br>

## Task 2:

### A.Try without NLP
* OUTPUT:
`Synonyms for UK),: (McCarthy,0.962571125569467) (Hughes,0.9521189049186779) (UK).Back,0.951461418806083) ((Ireland),,0.9501190786408459) ((France),,0.9489086530271561) (Brown,0.9470419258674517) ((South,0.9465999506383753) (Thomas,0.9438828876568712) (Hill,0.9436321760267647) (Davis,0.942268379579429)`


### B.Try with Lemmatization
* OUTPUT:

### C.Try with NGrams
* OUTPUT:























============
**Source Code**
[Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_4/ICP4.py)

**NewsFile.txt**
[Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_4/NewsFile.txt)

**Output results file AS .ipynb**
[Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_4/ICP4.ipynb)

Screenshot for results:
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_4/screenshot.png)

**All other files:** [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/tree/master/ICP_5)

## Evaluation & Discussion:
First, I faced issue installing sparks with python then i had to install python 2.4.17 to get it works.
and second I had problem connecting to the server so i googled for solution and it worked fine , the issue was said space is not enough but i managed to solve them very quick. Also, and my laptop has some issues. however, the 3 transformations and 3 actions were performed successfully.

## Conclusion:
In conclusion, I was able to do assignment 4 with some help from google & youtube :) and my classmate.
And I learned how to modify texts using Python. However, this ICP 4 was extremely hard to apply even with helps.