# Federation framework for data Sharing: F2Share

The software Federation Framework for data Sharing (F2Share) allows to federate data from heterogeneous data sources. For instance, biobank data can be integrated with register data, lab data, research data etc. This software framework is based on Elastic Stack and in-house developed modules to integrate all the component in an automated workflow.

![General architecture](https://github.com/MIABIS/wiki-images/blob/master/general-architecture.png)

Each member of the federation will:
* Map its data to the standard established by the federation 
* Allocate a data repository to export the data 
* Install a program to notify when the data in the repository has changed

The central server of the federation extracts, transforms and loads data from each client in a central index from where data is visualized through a very flexible and advanced visualization  and exploration tool.![general worflow](https://github.com/MIABIS/wiki-images/blob/master/workflow.png)




