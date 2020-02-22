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
* OUTPUT:<br>
`Synonyms for UK),: (McCarthy,0.962571125569467) (Hughes,0.9521189049186779) (UK).Back,0.951461418806083) ((Ireland),,0.9501190786408459) ((France),,0.9489086530271561) (Brown,0.9470419258674517) ((South,0.9465999506383753) (Thomas,0.9438828876568712) (Hill,0.9436321760267647) (Davis,0.942268379579429)`
<br><br>
`Synonyms for full:: (Thomas,0.9856403576981622) (Hall,0.9684012721122709) (Ward,0.9608141416618294) (Hughes,0.9587973883743924) (Davis,0.9576771999298977) (Barry,0.9568888263266525) (Brown,0.9564469215631772) (UK).1989-90:,0.9500527895464463) (De,0.9469453556456076) (McCarthy,0.9452188418181828)`
<br><br>
`Synonyms for (France),: ((Spain),,0.9974491944484758) ((South,0.9972785985540746) ((Ireland),,0.9969446965411273) ((Brazil),,0.99692405856631) ((Netherlands),,0.9962391186477034) ((Norway),,0.9959346327382664) (Davies,0.995303900471732) ((Nigeria),,0.9948576295020597) ((Senegal),,0.9946612780782357) ((Nottingham,,0.994077719941319)`
<br><br>
`Synonyms for (Ireland),: ((Netherlands),,0.9974272044234447) ((Liverpool,,0.9972731384051695) ((Senegal),,0.9971601003230329) ((France),,0.9969444755971605) ((Norway),,0.9966806949059032) (Davies,0.9965270502222204) ((South,0.9964424464945943) ((Nottingham,,0.9964192886814185) ((Hull,,0.9964017298185125) ((Spain),,0.9958857539774546)`
<br><br>
`Synonyms for (Liverpool,: ((Ireland),,0.9972735321552478) ((Senegal),,0.997094138913542) ((Birmingham,,0.9970669758350523) ((Hull,,0.9968661215630937) ((South,0.9958724527620136) (Davies,0.9958718933813839) ((Nottingham,,0.9958218113361463) (Thompson,0.9955195808423457) ((Sheffield,,0.9951767867305698) ((Middlesbrough,,0.9949954470413171)`
<br><br>
`Synonyms for map (border,0.9702781706724282) (89/90,0.9669876719431152) (Brazilian,0.964041664900858) (Charlie,0.9626398605867467) (Sydney,0.9585421526241535) (Crystal,0.952248772479821) (league,0.9483079474358929) (farthest,0.9452982309403364) (home,0.9438370596192788) (attack,0.939884572334791)`
<br><br>
`Synonyms for abroad (UK,,0.9956838566464234) (12,0.976483852804617) (first-team,0.9719246820113349) (stars,0.9699609519725068) (Alan,0.9616825809365345) (Africa,,0.9607240643431094) (ticket,0.9561205422163797) (20,0.9552669585930926) (people's,0.9530381603528805) (bomb,0.9528521350779177)`
<br><br>
`Synonyms for scanner: (features,0.9556133228048205) (sensor,0.9529516559111001) (Active,0.9507506984103079) (Shot,0.9496484766177956) (brighter,0.9460881225730449) (produces,0.9435835489735941) (app,0.9372010028379016) (mode,0.9363070774734898) (offers,0.9341741220251616) (heart-rate,0.9299826276895755)`
<br><br>
`Synonyms for foreign-born: (Metal,0.9592307293005895) (two,0.9476562331876603) (UK,,0.9448934903480358) (born,0.9355274543157568) (abroad2009-10:,0.9341108254990919) (first-team,0.933590197962531) (weapons,,0.9321958146610574) (89/90,0.9321039619148141) (Parisians,0.930799999888969) (nine,0.9267076846935272)`
<br><br>
`Synonyms for (Manchester,: ((Serbia),,0.9984563994596979) ((Birmingham,,0.9980968845661315) ((Glasgow,,0.9979581902156538) ((Reading,,0.9978869137293714) ((Belfast,,0.9977523319406828) ((Luton,,0.9976329210333197) ((Sheffield,,0.99758001318412) ((Leeds,,0.9974698176429743) ((Lambeth,,0.9973604094147943) (Kelly,0.9971945229477432)`
<br><br> <br>

### B.Try with Lemmatization
* OUTPUT:<br>

### C.Try with NGrams
* OUTPUT:<br>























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