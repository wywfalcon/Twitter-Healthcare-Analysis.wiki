## Discussion Notes : 5/29/2013
### Agenda :

1. Analysis data set ready for some common words and medical hashtags.

2. Classify Medical vs Non-Medical in progress. (Using clustering)

3. Discuss algorithm, data science technique to approach the next goal.

4. Discuss a technique to look at 1% live stream for Medical Information.


### Ideas discussed :

1. Spam filtering : We need to discard tweets related to marketing and spam. Mr. Hugo looking into this. Join him if this topic interests you.

2. ICD-9 Codes : Could we potentially use these codes to filter out and classify relevant tweets. General consensus was that twitter users might not use such details.

3. Medical API’s / Medical Dictionaries - Is there a simple dictionary / API which we could use to classify data. Tapan and Chenchal looking into this. Let them know if you come across something useful. (example : www.dictionaryapi.com)

4. Correlation Analysis for common Diseases : Collect data for common disease terms like, Asthma, Flu, Cancer, COPD, Diabetes. (Pratik to do).

Analyse this data and find correlated medical subjects. Sara and Patrick to work on this. Data set will be available by Saturday. Do join them and share your ideas on this analysis.

5. Correlate sentiment findings to medical cost, waiting time etc by state / city. A useful resource could be : http://www.cms.gov/Research-Statistics-Data-and-Systems/Statistics-Trends-and-Reports/Medicare-Provider-Charge-Data/index.html  


### Announcements :

1) Data Scientist (Sayali Kulkarni) who has worked on twitter feeds in the past to join us on this Saturday’s conference. Will give pointers for analysis.

2) Meetup organized for Bay area Residents (at 900 E Hamilton Avenue, Campbell) to coincide with Saturday conference. Please RSVP

3) Number of attendees limited to 25. Please RSVP

### Action Item :
Vote and discuss on Ideas at Trello. Sign up for tasks at Trello. 




## Discussion Notes : 5/25/2013
### Summary :

1. Data collection is going on very well. A couple of more ideas being explored.

2. An approach for classifying Medical vs Non-Medical is underway. The system will only improve over time.

3. Looking ahead to start working with algorithms / models on Medical Data.

4. Inviting a data scientist during next Saturday’s Global conference to give inputs.

5. Also, inviting members of this project to write to me about models that we can implement to solve goals 2,3,4,5 (Trello). Ideally, would like 2 members to present during next weekend an algorithm / tool / model which we should consider implementing.  

### Data collection Phase:

- Good amount of Data for Hashtags collected (about 1 week 20 MB).

- Data for common words (‘Medical’, ‘Doctor’ ‘Hospital’) collected (1 Week - 50 MB - 1 Million Tweets)

Classification of tweets into Medical vs Non-Medical: (A clustering Analysis)

- Using clustering algorithm (Mallet - Topic Modelling). Refer to Clustering Analysis on Google Drive shared folder. Created 200 themes / topics. Currently 6 of us working to Classify these themes / topics into Medical vs Non-Medical.

- Idea is to classify clusters into Medical or Non-Medical and hence have a large set of tweets classified, which can then be used in a supervised algorithm to classify future tweets.  


### Data Collection continued

- Other common words to collect data

(Clinic, Nurse, Cancer, flu, Disease, 911, medicine, fever, surgeon  )  Please  add to this list.

- 1 % live stream data collection and Cleanup.

- Find top Hospital and their Usernames / Hashtags to collect data.

- Find influential medical websites, (These websites might give pointers to collect tweets)

Medical Words Dictionary / Taxonomy :

- Find a good source of all medical terms, disease names, symptom names, hospital names, etc.  

- This will help filter 1% live tweets into useful or non-useful information.



### Looking forward :

- Algorithms for further challenges

- Inviting a data scientist for next weekend’s conference.

- Also inviting presentations from members on useful algorithms for implementation.


Action Items :
Project is well underway. Lots of tasks described above needs input. Lookup tasks at Trello, and subscribe to tasks. Finally, a call for a short presentation during next weekend. 





## Discussion Notes : 5/22/2013

Attendees (Healthcare Twitter 1) : Lorren, Hugo, Rong, Tapan, Chenchal, Pratik

Attendees (Healthcare Twitter 2): Lorren, Omkar, Kartik, Liang, Scott, Joon, Pratik

　

### Data Collection : Format decision.

Step 1 - Collect entire tweet with all attributes in JSON format for

a) Medical Hashtags

b) Simple Medical Words

c) 1% live streaming data for USA

Step 2 - Run cleaning scripts (To be provided soon) to remove unuseful information and to convert the json file to a CSV file.

Step 3 - Share this cleaned CSV data with only the required fields and ziped up via google drive for everyone to download and analyze.

(If more fields are required in the future for analysis, we change the script in step 2 slightly and rerun step 2, 3 to share more fields for analysis)

　

### Classifying Medical vs Non Medical :

1. Distinguish medical tweets based on medical terms used in the tweet: Make a dictionary of medical words / diseases / hospitals etc. Create a taxonomy of medical terms, potentially look for information through Medical API's.

2. Directed graphs - Build a wordnet graph for Medicines, Medical words, Hospitals, Symptoms, drugs. Find relevant tweets using this graph. (Example - If two words close in the graph occur together, then the tweets are more medically relevant.)

Challenges : Creating a graph of such medical information could be extremely challenging.

Extension : Create a graph using the twitter data that we have collected, and some clusters will automatically be more medically relevant as compared to others. (This is similar to the concept number 2, proposed at Trello)

3. Find patterns using co-occurance of words -

Joon has uploaded some R scripts on github with the steps to use it. The script finds the co-occurance of 'n' Two Word pairs. It also lists down common adjectives and adverbs describing these word pairings.

(Pseudo code and Examples to be uploaded shortly)



### Further Medical Data extraction Ideas :

1. We should look at popular medical websites and extract tweets (understand which tweets to follow) from these websites.

2. Can we find out a good source of medical websites? Can we find a list of Hospital hashtags and get information relevant to hospitals in US? At least the top 50?

3. Also, Data collection to continue throughout the duration of the project.

4. Design consideration - Restrict analysis to high-impact tweets, defined as those with 1 or more retweets.

5. Keep track of flu, at the start of flu season.


### Miscellaneous.

1. What are the attributes of a tweet? How do we find the location of origin for the tweet?

“Tapan” to create a task list entry for summarizing the twitter attributes and will work on it,

2. Medical API's, Medical Websites :

Task list entry created. Require more hands to research on these topics.

3.'Number of tweets' attribute - can we use this to filter out irregular users? (Very low or very high tweets)


### Action Item :

1. Check out the task list at Trello and assign tasks on which you can help out or which interests you.

2. Also comment on the implementation ideas, Algorithms section and help break down some of them to next steps and approaches.

3. Research on software / algorithms / Analysis is always welcome.

4. Finally Check out the R scripts uploaded on github. Run them to get a feel of executing scripts in R.






## Discussion Notes : 5/18/2013

### Collaboration :


**Trello :** This will be our main collaboration forum. Do create an Id at https://trello.com/ if you have not created one already. Email me your Id to be added onto this forum. Tune into this forum on a regular basis. 


We will write down ideas / algorithms / techniques that we want to Implement. We will then break it down into tasks following which, members can pick up tasks out here to work on.


All questions technical / non technical can be posted here and someone will help you out.


**Google Drive :** For sharing all data


**Github :** All Source Code will be placed here.


**Github Wiki :** All Documentation (Individual and Group). Do contribute towards building a strong repository of resources. 


**Weekly Conference :** We will continue our weekly conference, on Tuesday / Wednesday via Google Hangout. Weekend conference on Saturday via Webex. 


This is the main forum where we cross-pollinate ideas, break them down into workable tasks and figure out which direction to move in. 


**I encourage everyone tuned into this project to attend these meetings**. As we are all geographically dispersed, the success of this project will depend on meaningful / efficient collaboration. 



### Discussion Points :

1) **Data extraction** - Current approach - Consider tweets with certain medical hashtags and common words like ‘Medical’, ‘Doctor’ etc. and build an algorithm to extract meaningful tweets based on our learning of these tweets.


Another suggested approach - Stream all 1% live tweets and then create an algorithm to extract Medical Tweets. Advantages, data collection is quicker and many medical tweets that we may otherwise miss due to our strong filtering criteria may now be possible to find. 


Both techniques have their pros and cons. For now, we will go ahead with both these strategies in mind. 


2) **Research** - Will need a team to research the available algorithms / research work that we can utilize to solve some of the challenges on this project. Researching these topics may give us more ideas on how to move forward. Document the research findings and present them during the weekly conference so we can decide the immediate implementation steps. 



3) **Collaboration between members from different professional background**. 

The strength of this project lies in the variety of professional and research background of the team members. We should leverage this to solve the challenges on this project. 


Try to complement all work with simple explanation (In case of code, I would add English Language Pseudo code so that non-programmers in ‘R’ for example would be able grasp it and use it).


We can form micro-teams where each member plays out a different responsibility. For instance Joon and I, along with other programmers will work with analysts, researchers, modelers in bringing to life some algorithms and creating insights.



4) **Miscellaneous** - 

List of collaborators is almost complete. I will take it down from github now and share it via google docs.


Future Events to be added to google Calendar


### Action Items :

Contribute to research on Wiki. Pick up tasks from Trello and list down your ideas and questions, so that they are open for discussion on this community.


Do Run Tweepy* scripts in Python and Tweepy Analysis Scripts in R. (This will get you setup with the environment for future code). If you face any challenges, post at Trello.  






## Discussion Notes : 5/15/2013

### Collaboration

1)	Github repository will be used only for code, data, analysis results.

2)	Github Wiki Pages will be used for all documentation. Members list, Goals, Ideas, Tasks have been moved to Wiki Pages.

3)	Feel free to add pages in the Wiki.

4)	We need a collaboration tool for continued and focused discussions – Couple of members suggested 
using Trello. Its extremely simple to use, and a great collaboration tool. 

5)	Moving forward, we will move all our discussions to Trello. ( https://trello.com )


### Conference Call

1)	We will have a **conference call on Saturday, 9AM PDT (-07:00 GMT)** for everyone who could not make it to the call on Tuesday / Wednesday. (All members are invited ofcourse)


### Task 0 : Collecting data for Medical Tweets Analysis

1)	Collaborate to collect twitter stream : From tweepy.py, Tweepy_hashtags_1.py, Tweepy_hashtags_2.py etc.


### Task 0 : Further Ideas

1)	Write an algorithm to identify co-occurrence of words with Medical Hashtahgs – Hence define if the Hashtag is relevant or not. (Given a Hashtag, define if it yields relevant Medical information or not)


### Some General Ideas :

1)	If we follow important medical tweets and their re-tweets, we might be able to create a graph of nodes in the medical tweets world. High level – Solve by thinking twitter analysis as a graph problem.

2)	We can find out hashtags for all US hospitals and then check the sentiment of those tweets to find the happiest hospital.

3)	Extend that concept to find out day of the week when patients are most frustrated.

4)	Find flu / disease trends using twitter.

_Using past twits_

5)      The impacts of the Boston bombing emergencies departments waiting times/service qualities 

6)      Rating/approval/confidence at the announcement of "ObamaCare"


### Finally :

1)	Many ideas / Many application areas – We need to define collectively what challenge we should try to solve, and what should be our direct next steps. Can’t solve everything. 

2)	Let’s share relevant material, whitepapers, Research and if possible compliment it with a summary and how we can utilize that information to this project. 

### Action Item :

1) Create a Trello Id and add your Trello Id to the Members List on the Wiki. I will add all of you to the Trello Project Forum. ( http://trello.com )