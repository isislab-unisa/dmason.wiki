# Simulation

This testing section expones which techniques has been used for testing the simulation fairness. In particular, has been tested the following simulation aspects:

* **Reproducibility**: Each ABM simulator respects this feature. When we run a ABM with a specific configuration, its behaviour has to be the same each time that we run the simulation using the same configurations.
* **Missing** **Agents**: Due which the simulation will be run in distributed environment, some agents can migrate from a LP to another, so if the communication layer has a fault some agents couldn't be scheduled and then gets lost.