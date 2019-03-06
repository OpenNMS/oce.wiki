# Documentation

## What is OCE?

### AIOps for OpenNMS

* Fault correlation
* Anomaly detection for time series (soon)

### Support multi-vendor stacks

To effectively use OCE, event & alarm configuration needs to enriched with additional meta-data.

In OCE we currently provide configuration optimized for Cisco stacks:
 * Syslog patterns and event/alarm definitions for common Syslog messages and SNMP traps

Help wanted to add/improve support for other vendors.

What do we need to do to add other vendors?
 * Build event definitions - properly set alarm-data tag with proper managed-object references
 * Possibly extend the meta-model
 * Possibly write event enrichment/translation rules

[Talk to us](https://chat.opennms.com) if you need help here

### An OpenNMS plugin

OCE is built on top of the [OIA](https://github.com/OpenNMS/opennms-integration-api)

Leverage the OIA for your own extensions

## How does correlation work?

### Inventory in OpenNMS is converted to a graph

### Alarms are attached to the graph

Managed object type and instance

### We group alarms on the graph into clusters

Different clustering algorithms can be used:
* DeepLearning
* DB-Scan

### We create situations for related alarms

Situations themselves are managed like alarms

Drools rules for managing acknowledgments, severities.

## How do I get started using OCE?

### The easy way (Deployment A)

Run OCE in OpenNMS
Send event & alarm history to Elasticsearch

### The hard way (Deployment B)

Better scale & resilience

```
Minion ->  Kafka -> OpennNMS -> ES
           |    |      |
           |   Zk      PG
           |    | 
           --> OCE on Sentinel 1
           --> OCE on Sentinel 2
```

### Things that should be setup

* Event history in Elasticsearch
* Alarm history in Elasticsearch
* Feedback in Elasticsearch

## How do I customize the configurations?

* How to edit event configuration?
* How to edit syslog patterns?

## How do I update the model?

Maybe edit the event configuration
Maybe edit the Groovy scripts
Maybe make code changes to the ManagedObjectExtension 

## How do I upgrade the solution?

There's a lot of moving parts and this is all very new

## How do I monitor the solution?

* TODO: Add heartbeat to OCE engine
  * Engines should synthesize a situation, rules in OpenNMS should expect this situation to be present, otherwise trigger another alarm
  * We could use this to validate that HA is functioning - we're only getting the things we expect once
* TODO: Build Helm dashboards for deployment A and B
  * Dashboard should contain an alarm table panel filtered for the alarms above

## How do I train the engine?

### Start by giving feedback

Enable and use existing feedback mechanism

Tag what's right and what is not

TODO: We really need to able to create *new* situations using feedback
TODO: We should also be tagging the root cause when giving feedback

### Export the dataset

Currently done using the `[OnmsExportCommand](https://github.com/OpenNMS/oce-tools/blob/master/main/src/main/java/org/opennms/oce/tools/main/OnmsExportCommand.java#L37)`

TODO: Package functionality from oce-tools project in a way that let's users easily export
TODO: Can we help anonymize the data to make it easier to share?

### How do I use the dataset to train the model?

Extract model from OCE project

Train with https://uber.github.io/ludwig/

### How do I deploy the updated model?

Update model path in OCE configuration
