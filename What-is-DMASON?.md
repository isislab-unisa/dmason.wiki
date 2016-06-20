#DMASON
DMASON is a parallel version of the [MASON](http://cs.gmu.edu/~eclab/projects/mason/) library for writing and running simulations of Agent based simulation models.

Agent-based simulation models are an increasingly popular tool for research and management in many, different and diverse ﬁelds. In executing such simulations the “speed” is one of the most general and important issues. The traditional answer to this issue is to invest resources in deploying a dedicated installation of dedicated computers. D-MASON is a parallel version of the MASON, a library for writing and running Agent-Based simulations. D-MASON is designed to harness unused PCs for increased performances.

## Why Distributed MASON?

Among the motivations to our focus on distributing the simulation on several machines, we can underline how the need for efficiency among the Agent-Based modeling tools is well recognized in literature: many reviews of state-of-the-art frameworks place “speed” upfront as one of the most general and important issues. While a consistent work has been done to allow the distribution of agents on several computing nodes, our approach here is different in principle: we want to introduce the distribution at the framework level, so that the scientists that use the framework (domain experts but with limited knowledge of computer programming and systems) can be unaware of such distribution.

## Install DMASON
To install DMASON you need download [Apache Maven](https://maven.apache.org/download.cgi) and the DMASON project from git repository. Now you have to run the following command in the main directory of DMason project

` $ path_to_apache-maven/bin/mvn -Dmaven.test.skip=true clean package `

This command builds project and creates a folder called target in which you can find the executable jar for DMASON
Note: you have to download a version of Apache ActivemQ greater or equal to 5.12.3 

## Execute DMASON 
