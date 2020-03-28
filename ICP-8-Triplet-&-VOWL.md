### Student Info:
* **Github:** [GitHub Link](https://github.com/Alshaikh1abbas/CS5560-KDM)
* **Name:** Abbas Alshaikh
* **Class ID:** 2

## Requirements:
1. Take Two or more Abstract<br>
2. Perform OpenIE(triplet extraction)on the Abstractsby using python and haveTriplets ready for ontology <S,P,O> <br>
3. Create the ontologies from the triplet using Protégé tooland:<br>
  * List the unique Predicates <P>
  * List the unique Subjects <S>
  * List the unique Objects <O>
4. Display your ontology using VOWL (http://www.visualdataweb.de/webvowl/)<br>

-------------------------------------------

### Workflow:
THE WORK DONE IN 2 PARTS: <BR>
### PART 1: on Python
1. Creating a new Project named as 'ICP8' and put it inside folder called "ICP_8" . 
2. As we did in ICP_3 we do triplet extraction from sentences python.
3. Import StanfordCoreNLP after downloaded it in my pc.
4. Connect to server.
<br> `java -mx1024M -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9000 -timeout 15000`.
4. Call the 2 sentences (Abstract 1) & (Abstract 2).
  * Abstract 1:<br>
         *`Linda is PhD student . she is studying at the University of Missouri Kansas City . she is doing her PhD in the area of natural language processing . she has a friend called Brenda who is an MSc student in the same College. Linda also works a grader in the University. There are a few other academic staff who work along with Linda`.
  * Abstract 2:<br>
         *`A Gene, which is a short form of genetic material acts as a gourd creating proteins human body. a mutation in gene is the real cause of a disease. a mutation in the gene affect proteins in the body which cause disease. there is a lot of research going on about identifying diseases and the corresponding proteins affected. the diseases and their corresponding proteins are cited in a lot of papers and these are called citations. a great deal of details about genes proteins and diseases are discussed in the citations. Citations are an essential part of the academic research`.
5. Run the python code to do the triplet extraction on both sentences.

### PART 2: on Protege
1. Creating a new Project named as 'ICP8' and put it inside folder called "ICP_8" on Protege. 
2. Start insert values to create actual results.
3. Display your ontology using VOWL link
4. Capture the outputs visualization results.
5. Finally, created wiki report and take screenshot.


### In Both Abstracts 1 & 2:
[1]- List the unique Predicates : <br>
_* CitedBy, FriendOf, SubClassOf, InstanceOf ._
<br>_* Discusses, Discussed_In, Codes_For, Is_Coded_By, Involved_In ._
<br>[2]- List the unique Subjects:<br>
_* Linda, Brenda, PhDStudent ._
<br>_* Citation ._
<br>[3]- List the unique Objects:<br>
_* Student, Person, AcademicStaff, Paper ._
<br>_* Protein, Disease, Gene ._


### Screenshot for results:
**Class Hierarchy & Entities:**<br>
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_8/Class%20Hierarchy.png)<br><br>

**Individuals by Class:**<br>
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_8/Individuals%20by%20Class.png)<br><br>

<br>**Note: this example about Life forms**<br>
**Here is Full Visualization graph**<br><br>
![](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_8/Full%20Visualization%20graph.png)<br><br>

**OWL file:** [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_8/ICP8.owx)<br>
**Python Code:** [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/blob/master/ICP_8/ICP8.py)<br>
**All other files:** [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/tree/master/ICP_8)<br>

## Conclusion:
In conclusion, I was able to do assignment 8 and it was similar to ICP3 & ICP 7. It was super easy to learn and apply.
And I learned how to modify texts using Protégé tool to get the visualization results. However, this ICP 8 was not as hard as ICP4, But it was kind of hard to apply even with helps.