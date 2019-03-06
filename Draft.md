# Documentation

## What is OCE?

The OpenNMS Correlation Engine (OCE) provides a framework for performing correlation of alarms (i.e. faults) into higher level situations.

### AIOps for OpenNMS

* Fault correlation
* Anomaly detection for time series (soon)

### How does fault correlation work?

#### Inventory in OpenNMS is converted to a graph

Nodes, their components and their relations are used to build a graph.

* [Insert Screenshot: Node page with SNMP interfaces listed]
* [Insert Diagram: Corresponding vertices and edges]

The vertices on the graph are referred to as "inventory objects".
Inventory objects (IOs) are linked to other IOs through their relationships.
The meta-model and inventory mapping logic in the [InventoryDatasource](https://github.com/OpenNMS/oce/blob/master/datasource/api/src/main/java/org/opennms/oce/datasource/api/InventoryDatasource.java) drive how the graph is layed out.

#### Alarms are attached to the graph

In OpenNMS, alarms can now be attached to specific managed object (MO) types and MO instances.

* [Insert Screenshot: Alarm table in Helm]
* [Insert Diagram: Graph with alarms attached to the vertices]

The association is performed when alarms are created using an [OIA extension](https://github.com/OpenNMS/opennms-integration-api).

#### We group alarms on the graph into clusters

We aim to group the alarms into clusters based on their level or similarity, and whether or not they share the same root cause.

* [Insert Diagram: Graph with circles around groups of alarms denoting clusters]

Different clustering algorithms can be used:
1. Deep Learning (AI with TensorFlow) 
1. DB-Scan (Unsupervised ML)

#### We create situations for related alarms

When we determine that a group of alarms are related, we send an event to OpenNMS.
OpenNMS will then create a new situation for the set of related alarms.
Situations are also managed like alarms.

We use Drools rules for managing the state of all alarms including situations.
These are used to propagate the severity: the severity of a situation is the maximum severity of all related alarms + 1
They are used to propagate acknowledgments: if all of the related alarms on a situation are acknowledged, then the situation is also acknowledged.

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

The OCE framework built on top of the [OIA](https://github.com/OpenNMS/opennms-integration-api)

Leverage the OIA for your own extensions.

## How do I get started using OCE?

### The easy way (Deployment A)

Run OCE in OpenNMS
Talk about how we integrate with OpenNMS (OIA)
Send event & alarm history to Elasticsearch

### The hard way (Deployment B)

Better scale & resilience
Talk about how we integrate with OpenNMS (OIA)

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

Depends on how much we're changing:
* Maybe edit the event configuration
* Maybe edit the Groovy scripts
* Maybe make code changes to the ManagedObjectExtension

Give examples of each?

## How do I upgrade the solution?

Based on your feedback, we'll be making frequent updates to improve the solution.

Upgrade procedure depends on the deployment types and how OCE was installed.

### From Maven plugin repository (proposed):

In the Karaf shell:
```
$ # uninstall the feature
$ feature:uninstall opennms-oce-plugin
$ # uninstall the .kar package
$ kar:uninstall opennms-oce-plugin
$ # refresh
$ feature:repo-refresh opennms-plugins
$ # re-install the .kar
$ # install the .kar package
$ kar:install opennms-oce-plugin
```

### By RPM/Deb

1. Remove .kar from deploy
1. Uninstall feature(s), uninstall .kar
1. Update package
1. Re-install feature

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

* TODO: We really need to able to create *new* situations using feedback
* TODO: We should also be tagging the root cause when giving feedback

### Export the dataset

Currently done using the `[OnmsExportCommand](https://github.com/OpenNMS/oce-tools/blob/master/main/src/main/java/org/opennms/oce/tools/main/OnmsExportCommand.java#L37)`

* TODO: Package functionality from oce-tools project in a way that let's users easily export
* TODO: Can we help anonymize the data to make it easier to share?

### How do I use the dataset to train the model?

Extract model from OCE project

Train with https://uber.github.io/ludwig/

### How do I deploy the updated model?

Update model path in OCE configuration
