#Spark
In order to use Spark with XtreemFS you have to configure an Hadoop 2.x installation with XtreemFS as file system (see "Hadoop integration" in XtreemFS user guide) and a Spark installation with YARN support (see https://spark.apache.org/docs/latest/running-on-yarn.html).
 
Use ```bin/spark-submit``` with the following option to run a job:
 
1. ```--jars <Path to XtreemFSHadoopClient.jar>```
2. ```--master yarn-client``` or ```--master yarn-cluster```

You can test your installation by running a Spark example, e.g:
```
./bin/spark-submit --jars lib/XtreemFSHadoopClient.jar --master yarn-client examples/src/main/python/wordcount.py /test.txt
```
For more configuration details for Spark-on-YARN see https://spark.apache.org/docs/latest/running-on-yarn.html

#Flink
Requires:
- Hadoop 2.x installation with XtreemFS as file system (see "Hadoop integration" in XtreemFS user guide)
- Flink 0.8 or higher

Follow these steps to use Flink with XtreemFS:

1. copy the XtreemFSHadoopClient.jar to ```$FLINK_HOME/lib/```
2. Start Hadoop YARN servers:```$HADOOP_HOME/sbin/start-yarn.sh```
3. Start a Flink YARN session: ```$FLINK_HOME/bin/yarn-session.sh -n <number of YARN containers>```

Now you can run a Flink example to check if everything is running correctly:

```
$FLINK_HOME/bin/flink run examples/flink-java-examples-0.8.0-WordCount.jar \ 
   xtreemfs://localhost:32638/test.txt \
   xtreemfs://localhost:32638/result.txt
```