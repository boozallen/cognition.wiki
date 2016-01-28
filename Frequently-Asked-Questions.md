####What is an .hprof file and why is it in the ElasticSearch folder?  
* .hprof is a memory profile record that is written when an OutOfMemory exception occurs. You can read it with the Eclipse Memory Analyzer (http://www.eclipse.org/mat/) or a similar tool

####What types of data can be ingested into Cognition<sup>TM</sup>?  
At this time we have ingest modules for the following data types:
* BlueCoat Web Proxy
* ProofPoint TAP
* Active Directory logins
* HBSS host monitoring
* XML
* JSON
* CSV / TSV
* NetFlow v5 and v9
* SourceFire IPS
* DNS logs
* McAfee Web Proxy
* ISA Logs
* CyBox / Taxii
* Common Exchange
* Format (CEF)  

####What alternatives to Storm and Spark were considered in architecture development?
* <b>Troposphere</b> - Troposphere has a proprietary ingest pipeline, which was considered. It was not chosen because not enough people on the team were familiar enough with all of its subtleties. Our team found that it is not as flexible or general purpose as Storm/Spark.
* <b>Logstash</b> - Our team has in the past used Logstash to support ingestion into Elasticsearch, but it isn’t as general purpose as was needed (works well for simple ingestion into ES, but not as easily or at all for Hadoop/Accumulo).
MapReduce - Our team found that Spark is orders of magnitude quicker in run-time and development time than MapReduce. 
* <b>Hive</b> - Hive is notoriously hard to configure and keep stable, our team had some success with it but it doesn’t support all desired operations.
* <b>Pig</b> - Our team tested against Pig and Spark was orders of magnitude faster than Pig for the same operations, also, Pig doesn’t support all desired operations.
* <b>Flink</b> - Our team is actively researching Flink to re-evaluate how it works with some real-world data ingest examples. In addition we are exploring whether our existing Storm topologies can be run in the Flink environment. At the time of original development, Flink was not viable—it wasn’t stable enough to support operations.
* <b>Others</b> - Other data ingest tools we’re investigating include Apache NiFi, Apache Apex, Spark Streaming and Twitter Huron. Initial results of this investigation are expected early December 2015 with the goal of reducing the time required to add new data sources and streaming analytics by a factor of ~10 (from 2 weeks to 1-2 days).