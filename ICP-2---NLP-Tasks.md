### Student Info:
* **Github:** [GitHub Link](https://github.com/Alshaikh1abbas/CS5560-KDM)
* **Name:** Abbas Alshaikh
* **Class ID:** 2

# Requirements:
In our second lab our goal was to
1.	Generate the following NLP tasks for the following sentence manually
Input: 
a.	The dog saw John in the park
b.	The little bear saw the fine fat trout in the rocky brook.

NLP Tasks:
a.	Part-of-speech (POS) tagger
b.	Named entity recognizer (NER)
c.	Co-reference resolution system

2.	Create an NLP project for the following tasks using CoreNLP
Input: Choose Dataset from the web (a text file)
NLP Tasks:
a.	Part-of-speech (POS) tagger
b.	Named entity recognizer (NER)
c.	Co-reference resolution system
d.	Sentiment Analysis


# Workflow:
1. I installed Python and Java on my laptop. 
2. Creating a PycharmProject named as "New".
3. on terminalrun this command ->pip  install stanfordcorenlp
4. Downloaded, StandfordCoreNLPAPI.
5. Then, copied English  language  jar file and save it within  the CoreNLPunzip  folder
7. I run command prompt in the same folder which is this command : 
`java -mx1024M -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9000 -timeout  15000`
8. on python typed these codes; (Lab2 source code) from spreadsheet.
9. then on terminal typed Python new.py to run the application 
10. Finally, created wiki report and recorded YouTube video.

# Part 1 of the Assignment;
for the (POS, NER & Co-reference) parts for each sentence will be like this :

**solve :**

for the (POS, NER & Co-reference) parts for each sentence will be like this :

**a-The dog saw John in the park**

POS: [('The', 'DT'), ('dog', 'NN'), ('saw', 'VBD'), ('John', 'NNP'), ('in', 'IN'), ('the', 'DT'), ('park', 'NN')]
Coref::[(saw Coref to The dog)]


**b-The little bear saw the fine fat trout in the rocky brook**

POS: [('The', 'DT'), ('little', 'JJ'), ('bear', 'NN'), ('saw', 'VBD'), ('the', 'DT'), ('fine', 'JJ'), ('fat', 'JJ'), ('trout', 'NNS'), ('in', 'IN'), ('the', 'DT'), ('rocky', 'JJ'), ('brook
', 'NN')]

Coref::[(saw Coref to little bear)]


# Screenshots: Part 2 of the Assignment;

**Connect to the server**
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_2/Connect%20to%20the%20server.png)

**code on python**
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_2/code%20on%20python.png)

**POS**
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_2/POS.png)

**Tokenize**
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_2/Tokenize.png)

# Codes & Files Links:
**Lab2 source code.tex**
[Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_2/Lab2%20source%20code.tex)

**command for the icp2.txt**
[Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_2/command%20for%20the%20icp2.txt)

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