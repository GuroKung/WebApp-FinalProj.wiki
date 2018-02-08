Welcome to the WebApp-FinalProj wiki!

# Architecture Overview

![](http://s33.postimg.org/7yf82fjkf/Screen_Shot_2559_05_28_at_11_31_21_AM.png)

The Frontend is made up of 3 servers, a load balancer and two front end client servers. The load balancer uses nginx and the two servers use AngularJS with NodeJS. The Backend is made up of 3 servers, a Master Node and two workers(slaves). The Master Node is installed with NodeJS to handle REST API requests from the two AngularJS client servers. The workers servers help with processing when a pig file has to be executed.

NodeJS uses external library called  ‘express’ for making API, NodeJS also uses for creating a child process to execute command.

The Frontend receives sentences from textarea in the web page and convert them into JSON format. The JSON is sent to Backend(NodeJS) via HTTP POST request and NodeJS will create .txt file from the given request then sent to hdfs file system, which is located in the master as well. It has a callback function, which executes pig once the input .txt has been saved in the hdfs successfully. Pig will query in the preprocessed files, stored in the hdfs, then NodeJS will get the result txt file once the query has finished from hdfs and send the result back to the client.
