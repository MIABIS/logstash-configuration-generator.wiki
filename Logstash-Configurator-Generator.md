# logstash-configuration-generator

This [program](https://github.com/MIABIS/logstash-configuration-generator) is a jar file in the server that automates the process of creating the configuration files for each client in the federation. The configuration files are processed by [Logstash](https://www.elastic.co/products/logstash) to temporarily store the beats data in the database and then to create the index in [ElasticSearch](https://www.elastic.co/products/elasticsearch) to be visualized and explored in [Kibana](https://www.elastic.co/products/kibana). 
The logstash-configuration-generator program should be located in the server of the federation.   

## Use

* Each new member of the federation will map its data to the standard of the federation and provide the management of the federation with the results from the mapping. 
* A server administrator will run the logstash-configuration-generator for each new member. the result of the data will be automatically placed in the configuration folders used by Logstash. 
* A notification should be sent to the member to start the local Filebeat in the client to start listening to the data repository where the data to be shared is located.
* In the server, 2 instances of Logstash are runing together with one instance of ElasticSearch to procese the beat data and create the index. Kibana is runing as a web service to visualice the index. 

## Command line

logstash-configuration-generator < port >,< path-entity >,< prefix >,< path-mapping >,< type >,< deep >,< path-mysql >,< dbname >,< dbuser >,< dbpassword >

### Parameters
1. port: port used by filebeat in the clients (5066)
1. path-entity: Complete path to the standard definition entity.json in the the server (C:\workspace\LogstashConfigurationGenerator\resources\entity\entity.json)
1. prefix: unique prefix used to merge with the key filed in the data to make it uniquely identify documents (rows) (KIBB)
1. path-mapping: path to the folder where mapping results are stored for the given client (C:\workspace\LogstashConfigurationGenerator\resources\logstashtestfiles\)
1. type: Type given to the organization to configure the local filebeat file (ki_data)
1. deep: deep of the local repository of the client (3)
1. path-mysql:  Path to the MySQL connector in java (C:/logstash-5.0.1/mysql-connector-java-5.1.40-bin.jar)
1. dbname: name of the database (miabis-federation)
1. dbuser: root name for the database (root)
1. dbpassword: password for the root of the database (********)

Example command line 

### Example files generated

[Examples](https://github.com/MIABIS/logstash-configuration-generator/tree/master/generated)

