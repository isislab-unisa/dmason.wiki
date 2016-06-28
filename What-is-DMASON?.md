#DMASON
DMASON is a parallel version of the [MASON](http://cs.gmu.edu/~eclab/projects/mason/) library for writing and running simulations of Agent based simulation models.

Agent-based simulation models are an increasingly popular tool for research and management in many, different and diverse ﬁelds. In executing such simulations the “speed” is one of the most general and important issues. The traditional answer to this issue is to invest resources in deploying a dedicated installation of dedicated computers. D-MASON is a parallel version of the MASON, a library for writing and running Agent-Based simulations. D-MASON is designed to harness unused PCs for increased performances.

## Why Distributed MASON?

Among the motivations to our focus on distributing the simulation on several machines, we can underline how the need for efficiency among the Agent-Based modeling tools is well recognized in literature: many reviews of state-of-the-art frameworks place “speed” upfront as one of the most general and important issues. While a consistent work has been done to allow the distribution of agents on several computing nodes, our approach here is different in principle: we want to introduce the distribution at the framework level, so that the scientists that use the framework (domain experts but with limited knowledge of computer programming and systems) can be unaware of such distribution.

## Install DMASON
To install DMASON you need download [Apache Maven](https://maven.apache.org/download.cgi) and the DMASON project from git repository. Now you have to run the following command in the main directory of DMason project

` $ path_to_apache-maven/bin/mvn -Dmaven.test.skip=true clean package `

This command builds project and creates a folder called target in which you can find the executable jar for DMASON
Note: you have to download a version of Apache ActivemQ greater or equal to 5.12.2 

## Execute DMASON 

### DMASON on local node
Start ActivemQ 
Write or select you Distributed Mason simulation and run the main class
 
### DMASON on cluster
To run DMASON on cluster, you can follow these steps 


### Configure Java Development Kit 8 as default on all cluster's nodes
Download Java SE Development Kit 8 from oracle site. You can follow this instructions https://github.com/serfla/jdk-cluster-installer to set JDK 8 as default. 
Repeat this operation for all nodes of clusters.

### Generate DMASON's jar

Run maven install of DMASON project. Under **target** folder you can find the following files:
- *DMASON-3.1.jar*
- *resources* folder
 
You can create a folder called DMASON with these files. Now you copy this folder on all nodes of cluster. 

### Configure Activemq

On master node editing Apache ActivemQ configuration file 'resources/systemmanagement/master/conf/config.properties' in order to set ip and port of Apache ActivemQ:
- set ip   (default is 127.0.0.1), the same ip of master node
- set port (default is 61616)

### Run DMASON on cluster

On master node open a terminal e launch this command to start the master node

```sh
$ java -jar DMASON-3.1.jar -m master
```
In your web browser enter the address *http://127.0.0.1:8080* to start a Web UI of system management, if master node is on 127.0.0.1. You have to use latest version of *Google Chrome* or *Firefox* as web browser.   

Now, to start the slaves node you can open a new terminal on the master node and launch this command

```sh
#M is the max number of available cells that the slave nodes can execute
$ java -jar DMASON-3.1.jar -m worker -ip <ipactivemq> -p <portactivemq> -h <ipslave1 ipslave2 ... ipslaveN> -ns <M>
```
or you can launch this command on each slave node 

```sh
#M is the max number of available cells that the slave node can execute
$ java -jar DMASON-3.1.jar -m worker -ip <ipactivemQ> -p <portActivemq> -ns M
```

where M is the max number of available cells that the slave nodes can execute.

#Release notes
Please use the Apache ActiveMQ [5.13.3] (http://activemq.apache.org/activemq-5133-release.html) version, or version greater than or equal to 5.12.2.
