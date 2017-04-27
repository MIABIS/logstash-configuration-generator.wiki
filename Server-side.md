# Server side

The main tasks carried out by the server are:

1. Define the [standard](https://github.com/MIABIS/miabis-mapper/wiki/Standard-files) of the federation
1. Create the database representing the standard
1. Provide a web service for easy [mapping](https://github.com/MIABIS/miabis-mapper/wiki) of the local data to the estandard of the federation
1. Provide robust services for data extraction, trasformation and loading
1. Provide services for data visualization, exploration and sharing

The whole framework is mainly based on [Elastic Stack](https://www.elastic.co/products):

1. [Filebeat](https://www.elastic.co/products/beats/filebeat)
1. [Logstash](https://www.elastic.co/products/logstash)
1. [ElasticSearch](https://www.elastic.co/products/elasticsearch)
1. [Kibana](https://www.elastic.co/products/kibana)

Logstash "listen" to each Fileabeat through a selected port (default: 5066). In order to process each data source, Logstash uses configuration files. Each data site will have its particular configuration according to the results of the [mapping](https://github.com/MIABIS/miabis-mapper/wiki/User-Guide).  The configuration files are automatically created in the server by the [logstash-configurator-generator](https://github.com/MIABIS/logstash-configuration-generator) and placed in folders where Logstash finds the configuration files.
The ElasticSearch index is created in two steps:
1. Logstash process each filebeat data according to each configuration file and temporarily stores the data in a database (-we suggest using MySql database)
1. Logstash extract the data from the database and create or update the ElasticSearch index

It means that 2 instances of Logstash are runing in the server separately, one for processing and storing the beats in the database and another for creating the ElasticSearch index from the database.

[Kibana](https://www.elastic.co/products/kibana) is the visualization tool used by this framework to allow users explore the data from all the data sites. Once the index is created, it is visualized in [Kibana](https://www.elastic.co/products/kibana). Kibana requires to be configured to visualized the index (or indexes creted by ElasticSearch).

For more information, please get familiar with the [Elastic](https://www.elastic.co/) products.

