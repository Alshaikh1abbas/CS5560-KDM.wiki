# Github links:
https://github.com/Alshaikh1abbas/CS5560-KDM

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
8. on python typed these codes;
`from stanfordcorenlp import StanfordCoreNLP
# Preset
host = 'http://localhost'
port = 9000
nlp = StanfordCoreNLP(host, port=port, timeout=30000)
f = open("C:/Users/New LT-X/Desktop/Task.txt", "r")
# The sentence you want to parse
sentence = f.read()
# POS
print('POS：', nlp.pos_tag(sentence))
# Tokenize
print('Tokenize：', nlp.word_tokenize(sentence))
# NER
print('NER：', nlp.ner(sentence))
# Parser
print('Parser：')
print(nlp.parse(sentence))
print(nlp.dependency_parse(sentence))
# Close Stanford Parser
nlp.close()
`
9. then on terminal typed Python new.py to run the application 
10. Finally, created wiki report and recorded YouTube video.

# Screenshots:


# For video check this link below : 
Link:

# Evaluation & Discussion:
First, I faced issue installing apps and second I had problem connecting to the server so i googled for solution and it worked fine , the issue was said space is not enough but i manged to solve them very quick.
this was the orginal command:
java -mx4M -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9000 -timeout  15000
and this new command solved it:
java -mx1024M -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9000 -timeout  15000
just downgrade form 4G to 1G.

# Conclusion:
In conclusion, I was able to do assignment 2 with some help from google and my classmate. And I learned how to modify texts using Python.