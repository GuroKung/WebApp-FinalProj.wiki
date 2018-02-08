# API
Using NodeJS for making and execute command via API,  it receives the JSON from client that contains data of searched text, create a file called ‘textInput.txt’ from the given data, then sent it to hdfs file system.

Waiting for a callback, which executes pig once the ‘textInput.txt’ has been saved in the hdfs successfully. Pig will query in the preprocessed files, stored in the hdfs, then NodeJS will get the result file once the query has finished from hdfs, then send the result back to the client in the format of JSON.

# Hadoop
An open-source software framework for distributed storage and distributed processing of very large data sets, consists of a storage part, known as Hadoop Distributed File System (HDFS), and a processing part called MapReduce. 

We have setup and config master node and 2 slave nodes. First setup with master node, the hdfs file system and all input file store here. Once the configuration is finished, we have copy the hadoop file from master to all slave. so, all cluster has same configuration.

Also, generate the ssh key and send slaves the public key to enable master and slaves node to communicate via ssh protocol.

# PIG
A platform for creating MapReduce programs used with Hadoop. The language for this platform is called Pig Latin. Pig Latin abstracts the programming from the Java MapReduce idiom into a notation which makes MapReduce programming high level, similar to that of SQL for RDBMSs.

In the master node server, we have a pig file called ‘webAppProject.pig’ that read the input file in hdfs. First input is the novel data file, second input is the text file which has the data from client, then processing the data and gives the result in output folder.

# Processed File
![pig_pic](http://s33.postimg.org/6qo6y1wpb/Screen_Shot_2559_05_28_at_6_28_51_PM.png)

We use python and some external library called ‘gutenberg’ to pre-processing the file into the format that helps Pig query easier 

# Issues & Bugs
## Issues1
API is able to execute file and command, but somehow it cannot receive text input via requests, then is unable to write into a ‘inputTextfile.txt’. So, pig processing data with same input and same output it send back to client.

Anyway, manual text input and pig execution in server given the properly output to API 

## Suggestion & Solution
It seems like I forget to use library called ‘body-parser’ , body-parser extracts the entire body portion of an incoming request stream and exposes it on req.body as something easier to interface with, by adding it should make the API working properly.

## Issues2
Pig is working properly, but if data is too much it might collapse I/O DataStream

## Suggestion & Solution
It probably because Pig read through all the files and lines that cause a lot of load. Another group that use Pig also say that they have some problem with memory too.

So, try separating input, use smaller input or change hadoop processing method by change into HBase instead.