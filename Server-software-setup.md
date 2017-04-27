# Server side

The whole framework is mainly based on [Elastic Stack](https://www.elastic.co/products). 

Logstash "listen" to each fileabeas through a selected port (default: 5066). In order to process each data source, Logstash uses configuration files. Each data site will have its particular configuration according to the results of the [mapping](https://github.com/MIABIS/miabis-mapper/wiki/User-Guide).  The configuration files are automatically created in the server by the [logstash-configurator-generator](https://github.com/MIABIS/logstash-configuration-generator) and placed in defined configuration folders where Logstash finds the configuration files.
