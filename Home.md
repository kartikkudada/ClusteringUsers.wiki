Using collaborative filtering on clickstream data (songId , userID , timestamp), 
Created clusters of users based on similar choice of artists they listen for . These clusters used for send notification to users when favorite artist launch any new song.

There are two dataset used which is present in AWS S3 bucket.
A) user Clicksteam data 
[userID ,timestamp,songID,date]

B) songmetaData
  [songID,artistId]

Steps involved for solution 
step 1 : Read the data from S3 bucket using accesskey and screteKey (if program is directly accessing S3) . Data can be read locally if file present in local machine.

Step 2. ALS(Alternating Least Squares) algorithm is used .

Reference :
https://spark.apache.org/docs/2.2.0/mllib-collaborative-filtering.html