### Python Files

Tweepy.py - Twitter Streaming written for extracting live tweets related to some predefined words. (Example 'medical', 'hospital' etc.)

medical_tweet_streamer.py - Modifciation of Tweepy to filter twitter feeds based on Symplur medical hashtags stored in medical_hashtags.json.


### Results
Hashtag2_results.txt - Deprecated output from now obsolete script Tweepy_Hashtags_2.py (running for approximately 8 hours). Similar output can be generated now by running medical_tweet_streamer.py.

(Lets plan not to dump output text files to git repo, may be google drive or dropbox?)


### Others

config_template.json - Template for config.json, required to run Tweepy*.py

medical_hashtags.json - Collection of medical hashtags from Symplur, ...