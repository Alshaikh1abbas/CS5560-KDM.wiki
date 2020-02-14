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
5. then on terminal typed Python new.py to run the application 
6. Finally, created wiki report and Recorded YouTube video.


# Part A of the Assignment;

# Part B of the Assignment;

# Screenshots:

**Task.txt**
[Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_2/Task.txt)


# For video check this link below : 
[YouTube Link](https://youtu.be/lUZVnpDRbog)

# Evaluation & Discussion:
First, I faced issue installing apps and second I had problem connecting to the server so i googled for solution and it worked fine , the issue was said space is not enough but i manged to solve them very quick.
this was the orginal command:
java -mx4M -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9000 -timeout  15000
and this new command solved it:
java -mx1024M -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9000 -timeout  15000
just downgrade form 4G to 1G.

# Conclusion:
In conclusion, I was able to do assignment 2 with some help from google and my classmate. And I learned how to modify texts using Python.