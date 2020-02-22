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
2. Generate the output manually.
3. Run command prompt in the same folder.
4. Finding out the top TF-IDF's.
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
`Synonyms for 1989-90: (21,0.948156267186613) (abroad,0.9220475298462458) (Luis,0.9037815447480366) (11,0.8890202577699662) (Man,0.8840178913714164) (Ismail,0.881873916761871) (19,0.8742056411293339) (Steve,0.873497118658601) (nine,0.8723091664973603) (bear,0.8702905996844108)`
<br><br> <br>
`Synonyms for 2009-10: (Sunderland,0.9167030252725222) (20,0.9111889370252672) (1999,0.9022921045787294) (89/90,0.8956983239817979) (21,0.8943543809056937) (first-team,0.8924326763285045) (nine,0.8805120289911528) (Gaulle,0.8770974609537054) (Football,0.8763759269621625) (Nigel,0.8720617660383392)`
<br><br> <br>
`Synonyms for Ireland: (Denmark,0.9943820170526618) (Brazil,0.994234618877633) (Norway,0.993559327298652) (Belfast,0.9930216399804997) (Argentina,0.9923480779192143) (Southampton,0.9910861979369829) (Senegal,0.9907976393493976) (Nigeria,0.9905537996936384) (Cole,0.9897437773104354) (Shrewsbury,0.9895668328342668)`
<br><br> <br>
`Synonyms for Samaras: (Tsipras,0.9993161408709407) (Democracy,0.9981166178569383) (Papandreou,0.9974721091896743) (Antonis,0.9969408174512877) (destabilize,0.9966781945700804) (Venizelos,0.9965727900100835) (DISY,0.996224628519696) (Dunham,0.9961560802582639) (Nordyke,0.9960827419074306) (Anastasiades,0.9960159702525779)`
<br><br> <br>
`Synonyms for foreign-born: (first-team,0.9545969023883566) (wolf,0.9427796659194446) (Sunderland,0.9393353704862727) (2001-02,0.9317517513122472) (20,0.9261975421257719) (89/90,0.9247864014002444) (national,0.9088910367060582) (Football,0.9076284698044248) (England,0.9058814077248422) (talent,0.9012984918929188)`
<br><br> <br>
`Synonyms for Funnye: (Marian,0.9624867111652393) (Sasha,0.9369445608430031) (Denver,0.9276359811382716) (Review,0.9232992650835002) (rarely,0.9128747204330121) (Frasier,0.9119820583378598) (style,0.9107895571507969) (Malia,0.9104492388217583) (Illinois,0.905028538968142) (Holt,0.903582368533498)`
<br><br> <br>
`Synonyms for 89/90: (squad,0.9529780633026961) (league,0.9456487355681628) (Football,0.9440543931766924) (World,0.9337510681871433) (Sunderland,0.9265022441035802) (20,0.9254713441643062) (foreign-born,0.924785887391211) (attendance,0.9081230703300988) (Welsh,0.9046400946379833) (1999,0.9015281398552191)`
<br><br> <br>
`Synonyms for Lottery: (organizer,0.9669752547717555) (theatre,0.9628433380814738) (gunman,0.9589242887843139) (Draft,0.9491603788759972) (music,0.9457493414250457) (pick,0.937042826812369) (worst,0.9367409062675994) (carnage,0.9347175261223447) (migrant,0.9342030009564452) (armed,0.9332680499921612)`
<br><br> <br>
`Synonyms for Glasgow: (Middlesbrough,0.9984904547525901) (Davies,0.9981101506068768) (Sheffield,0.9972497399131925) (Edinburgh,0.9962470920076013) (Chester,0.9961224004111745) (Newport,0.9957630036826702) (Thompson,0.9956691883172546) (Bristol,0.9952979674186717) (Nottingham,0.9948252981262382) (Wolverhampton,0.994357479453437)`
<br><br> <br>
`Synonyms for gs4: (gs5,0.8354381455218409) (HTC,0.8312752974699607) (active,0.8166046865329282) (Alpha,0.7885500132141203) (Sony,0.770294415740274) (port,0.7531484076297325) (Store,0.7478964482222248) (overall,0.7455248735139834) (s4,0.7365716309802731) (iPhone,0.7290960063777422)`
<br><br> <br>

### C.Try with NGrams
* OUTPUT:<br>
`Synonyms for UK),: ((Manchester,,0.8190559570455747) ((Reading,,0.8012481232163268) ((France),,0.7980785645693973) ((Liverpool,,0.7922606405040824) ((Brazil),,0.7914232853622251) ((Nigeria),,0.7866036264213744) ((Ireland),,0.7852416422998612) ((Glasgow,,0.7786456830943536) ((Denmark),,0.7749030785263067) ((Netherlands),,0.7744502861580833)`
<br><br> <br>
`Synonyms for full:: (Allen,0.8389294918981434) ((Reading,,0.7680246800561534) ((Salford,,0.6941006119801721) ((West,0.6925541331329416) ((Serbia),,0.6863721616061184) ((Manchester,,0.6861516222955748) ((Netherlands),,0.6795388803694037) ((France),,0.6726350638584149) (UK),,0.6712102379984303) (Wilson,0.661850944431356)`
<br><br> <br>
`Synonyms for (France),: ((Finland),,0.8648343228711809) ((Ireland),,0.8586231096421645) ((Netherlands),,0.8557674921288698) ((Switzerland),,0.846200544443792) ((Birmingham,,0.8328115143022563) ((Brazil),,0.8312768823804695) ((Reading,,0.8260529204416449) ((Argentina),,0.825623495813109) ((Spain),,0.8188908672208086) ((Nigeria),,0.818506745984929)`
<br><br> <br>
`Synonyms for (Ireland),: (Murphy,0.9106425547592469) ((France),,0.8586236056263619) ((Greenwich,,0.8512932512941288) ((Iceland),,0.8468192211662678) (Doyle,0.8393569063418397) (Reid,0.829679907866602) ((Cambridge,,0.8281732738656109) (Brady,0.8263677799856258) ((Finland),,0.8252245281838757) ((Denmark),,0.81196596302076)`
<br><br> <br>
`Synonyms for (Liverpool,: ((Australia),,0.9070605122830259) (Watson,0.8777989681645554) ((Hungary),,0.8670850049458798) ((Belgium),,0.8635702244879698) ((Belfast,,0.8595627789768233) (Oldfield,0.85493925997677) ((Salford,,0.8443648606690707) ((Preston,,0.8439525973721296) (Cahill,0.8420500708917882) ((US),,0.837845583857351)`
<br><br> <br>
`Synonyms for map (Diego,0.644824841609271) (steam,0.6164848020907255) (reactor,0.5586134476440539) (Sydney,,0.5508485243240604) (DxOMark,0.5406121635361735) (plus,0.5381028315203665) (season.The,0.5335392818034059) (Active's,0.525077669360617) (lone,0.5220665485785662) (Blackburn,0.522018322124148)`
<br><br> <br>
`Synonyms for abroad (Nine,0.8827616710172548) (born,0.7510687164428044) (UK,,0.7469496157825155) (Four,0.7366585587881033) (Seven,0.698592331248698) (Eight,0.6836144074752406) (18,0.6624080297889492) (16,0.6260565497963034) (12,0.6110184866479422) (Diego,0.608021392841768)`
<br><br> <br>
`Synonyms for scanner: (fingerprint,0.9015751742696496) (scanner.,0.6906113717955565) (capacitive,0.6456036121478372) (dominates,0.5858724882137336) (scanner,,0.5751386432236928) (battery.,0.5276736745462508) (produces,0.519430799249455) (authentication,0.5067374201496242) (about.,0.5038991481014568) (M8,0.48352419583058204)`
<br><br> <br>
`Synonyms for foreign-born: (seven,0.597865041165935) (league,0.5627961473255062) (Fulham,0.5491569492690214) (20,0.5356563720885343) (CITY1989-90:,0.535154648489982) (two,0.5341963111789337) (five,0.5298852820226527) (retain,0.5270188303058887) (first-team,0.5080596643746451) (players,0.5069713387701751)`
<br><br> <br>
`Synonyms for 89/90: (squad,0.7414242066082252) (first-team,0.6971422585947904) (season,,0.6553853034120513) (stadium,,0.6345216690960082) (season,0.6226554022434487) (nine,0.6212317722611109) (Premiership,0.6026431366530745) (scene,0.5933080119983841) (Metal,,0.5855717522315874) (football's,0.5375557620244628)`
<br><br> <br>

## Task 3:
### Compare the results from (a) , (b) and (c)
<br><br>
Top Results from TF-IDF for a and c were very similar, which isn't very surprising considering the tokens being evaluated were very much the same, except c had many of the same tokens repeated. However, the Word2Vec synonyms found for the top words seemed to be quite different between a and c, with c generating what I believe slightly more accurate results for synonyms.
<br><br>
The TF-IDF results came out very different for b which is understandable seeing as many lemmatized words would have been changed. The Word2Vec synonyms also turned out to be relatively accurate.
<br><br>

### Screenshot for results:
****There is no screenshot for this ICP :) .<br><br>

**Source Code:** [Link](https://github.com/Alshaikh1abbas/CS5560-KDM/tree/master/ICP_5)

## Conclusion:
In conclusion, I was able to do assignment 4 with some help from google & youtube :) and my classmate.
And I learned how to modify texts using Python. However, this ICP 5 was not as hard as ICP4, But it was kind of hard to apply even with helps.