From the Karaf shell in OpenNMS, generate a ring topology:
```
feature:install opennms-enlinkd-shell
enlinkd:generate-topology --nodes 20 --topology ring
```

* TODO: Trigger faults via events that relate to the nodes we just generated.
  * Ideally on the same interfaces that have the links

