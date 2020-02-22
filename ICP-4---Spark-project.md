### Student Info:
* **Github:** [GitHub Link](https://github.com/Alshaikh1abbas/CS5560-KDM)
* **Name:** Abbas Alshaikh
* **Class ID:** 2

## Requirements:
### Using python library/custom code perform the following tasks:
**A- IE: Triplet Extraction:**
Perform triplet extraction on input sentences.
            
**B- WordNet Task:**
    Perform following lexical relations:
*      1. Hyponym (a more specific concept).
*      2. Hypernym (a more general concept).
*      3. Meronym (denotes a part of something).
*      4. Holonym (denotes a membership to something).
*      5. Entailment (denotes how verbs are involved).


## Workflow:
1. import json file from stanfordcorenlp folder. 
2. Creating a PycharmProject named as "New".
3. run command prompt in the same folder which is this command : 
`java -mx1024M -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9000 -timeout  15000`
4. most examples use these two:
> The biggest natural disaster in 2020 was the burning of the Amazon rainforest fire.
> The biggest natural disaster in 2020 was Coronavirus spread in China.
5. then on terminal typed Python new.py to run the application.
6. Implement codes
6. Finally, created wiki report and Recorded YouTube video.

-------------------------------------------

# Implementation

## Part A of the Assignment;

**Triplet Extraction**
Code: [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/Triplets%20Code.txt)

Screenshot for results:
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/screenshots/Triplets.png)


## Part B of the Assignment;
**WordNet Tasks**
<br> 
**1-Hyponym.**
<br> Code: [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/Hyponym%20Code.txt)
<br> Screenshot for results:<br>
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/screenshots/Hyponym.png)

**2-Hypernym.**
<br> Code: [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/Hypernym%20Code.txt)
<br> Screenshot for results:
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/screenshots/Hypernym.png)

**3-Meronym.**
<br> Code: [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/Meronym%20Code.txt)
<br> Screenshot for results:
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/screenshots/Meronym.png)

**4-Holonym.**
<br> Code: [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/Hyponym%20Code.txt)
<br> Screenshot for results:
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/screenshots/Holonym.png)

**5-Entailment**
<br> Code: [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/Entailment%20Code.txt)
<br> Screenshot for results:
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/screenshots/Entailment%20.png)

**WordNet:**
<br> Code: [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/WordNet%20Code.txt)
<br> Screenshot for results:
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/screenshots/WordNet.png)


**Source Code.py**
[Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_3/Code%20Source.py)

**All other files:** [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/tree/master/ICP_3)


## For video check this link below : 
[YouTube Link](https://youtu.be/7XMU9Uw-2ZA)

## Evaluation & Discussion:
First, I faced issue installing sparks with python then i had to install python 2.4.17 to get it works.
and second I had problem connecting to the server so i googled for solution and it worked fine , the issue was said space is not enough but i manged to solve them very quick.
this was the orginal command:
java -mx4M -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9000 -timeout  15000
and this new command solved it:
java -mx1024M -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9000 -timeout  15000
just downgrade form 4G to 1G.
however, the memory size wasn't enough to lunch the file so i had to make it up to 3Mb.


# Conclusion:
In conclusion, I was able to do assignment 3 with some help from google and my classmate. And I learned how to modify texts using Python. However, this icp was hard to apply even with helps.