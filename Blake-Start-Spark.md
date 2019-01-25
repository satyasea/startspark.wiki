# Welcome to the startspark wiki!

##  Learning Apache Spark 2.4

 Not blog-ready, but assembling and fleshing out some resources, pretty basic at this stage. Spark installed on Windows 10 localhost, Java 8, Map-reduce tested. Streaming example failed. Learning code pushed to github.  

**Telegraph Job Description: Sr. Java Developer (Spark/Scala)**
https://boards.greenhouse.io/telegraphhillsoftware/jobs/4129797002?gh_jid=4129797002

**Github Project**
URL https://github.com/satyasea/startspark

### **INTRO Map Reduce**
Among other things, Spark does map reduce, as in Wordcount example. What is map reduce? 

Here is a small example in Java, which takes a list of 6 items, and reduces them to a map of 3 entries.
https://github.com/satyasea/startspark/blob/master/src/main/java/startspark/apache/example/study/MapReduce.java

Here’s short article I wrote on AI using a Map for simple NLP command processing.
https://www.linkedin.com/pulse/virtual-assistant-avatar-ai-simplified-blake-rogers/

**NEXT Learning Spark Strategy**
Debug Streaming classnotfound
https://spark.apache.org/examples.html
https://github.com/apache/spark/tree/master/examples/src/main/java/org/apache/spark/examples


## HOW TO  Setup Spark

**Download Spark**
https://www.apache.org/dyn/closer.lua/spark/spark-2.4.0/spark-2.4.0-bin-hadoop2.7.tgz

** Windows**
Download winutils.exe from http://public-repo-1.hortonworks.com/hdp-win-alpha/winutils.exe.

**Spark on Windows - expertise**
https://dzone.com/articles/working-on-apache-spark-on-windows
https://stackoverflow.com/questions/25481325/how-to-set-up-spark-on-windows
https://hernandezpaul.wordpress.com/2016/01/24/apache-spark-installation-on-windows-10/
https://jaceklaskowski.gitbooks.io/mastering-apache-spark/spark-tips-and-tricks-running-spark-windows.html


## HOW TO Begin To Learn

Tutorial Examples
https://spark.apache.org/docs/latest/quick-start.html#basics
https://github.com/apache/spark/blob/master/examples/src/main/java/org/apache/spark/examples/JavaWordCount.java

## Code on Github Examples w/ output

WordCount
https://github.com/satyasea/startspark/blob/master/src/main/java/startspark/apache/example/study/RDDWordCount.java

Spark output
https://github.com/satyasea/startspark/blob/master/src/main/java/startspark/apache/example/study/console-spark


## HOW TO Solve a Problem

**Config Local fix**
https://stackoverflow.com/questions/38008330/spark-error-a-master-url-must-be-set-in-your-configuration-when-submitting-a

**Config Local Example**
SparkSession spark = SparkSession
       .builder()
       .appName("SimpleSpark")
       .config("spark.master", "local")
       .getOrCreate();

### HOW TO Coding the Java API and partitioned output

In order to do the Spark examples there is a reference to sc, or SparkContext. In order to run the examples which are just snippets, the object has to be created first. Researched how to create JavaSparkContext from a Session, create output partitions, and chain RDD and JavaRDD builder functions. I learned a second technique to read lines from JavaSparkContext instead of session. The context can initialize the output with number partitions, whereas the Session textFile reader only accepts the file path. 

       JavaSparkContext jsc = JavaSparkContext.fromSparkContext(session.sparkContext());
        JavaRDD<String> textFile = jsc.textFile(inputURL, numPartitionsInOutput);
        // JavaRDD<String> lines = session.read().textFile(inputURL).javaRDD();
        JavaRDD<String> lines = textFile.rdd().toJavaRDD();


### TRAINING 
O Reilly Spark Java/Scala intro video 

Ted Malaska, Cloudera 
https://www.youtube.com/watch?v=x8xXXqvhZq8 (40 min)

Notes

Threads
Distribution
Map Reduce (no DAG)

1 Driver (brain)
N Executors (worker)
Shuffle Service 
The Take
DAG - distributed acyclic graph (instructions from driver to executor - steps of operation, in “engine” in memory - not in disk)

More nodes = faster
Exchange data is step-wise

RDD (resilient distributed datasets - immutable) DataFrame - data has a schema
Flume  Java
Long lived applications
Actions - count, take, foreach
Transformations-  map, reduceby, reducebykey
