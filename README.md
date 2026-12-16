# About the presentation:

This presentation was made as part of the project I had to complete for a class called Data Intensive Fundamentals. During my completetion of this course we looked at the fundmentals and understanding of data aspart of big data. The primary skills I learned was using regex commands to search for a unique set of characters in the data I used for this project. In the presentation I demonstarted which commands I used to turn the dataset into a managable size, with this I also was able to learn how to make a new dataset into a csv and push it in git. This was a simmple but useful command because anytime I wanted to manipulate data without permanently altering the original I could just copy the new data into a new file and save it. After that I used pyspark in jupyter notebook to format and test my hypotheses, in conclusion both hypothesis could not be rejected but I did find useful information about traffic incidents.

## 1st Hypothesis:
Car crashes that are in the same direction are more likely to happen in situations where the driver is doing a left turn.  

## 1st Hypothesis conclusion:
Since there are 215k rows of data and not even a qurter of the data is said to have a Collison type that is same direction when the vehicle movement was turning left, my hypothesis of a left turn being in indicator for a same direction Collison is unlikely. 

## 2nd Hypothesis:
The proportion of car crashes occurring between 4 PM and 8 PM is greater than 50%. 

## 2nd Hypothesis conclusion:
The goal of this analysis was to determine whether more than 50% of car crashes occur between 4 PM and 8 PM. Using Spark, the proportion of crashes occurring in this time range was calculated to be approximately 27.7%. Since this value is less than 0.5, we fail to reject the null hypothesis. Therefore, there is insufficient evidence to conclude that most crashes occur between 4 PM and 8 PM in this dataset


<img width="726" height="511" alt="image" src="https://github.com/user-attachments/assets/be571652-6af6-4aa2-ad2d-ed5a446217eb" />
