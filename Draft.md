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
