# Overview

The cluster engine builds an in-memory graph that contains the inventory provided by the datasource.
Inventory objects are added to the graph as vertices and relationships among these objects are added as edges.
Alarms are then attached to the vertex for the inventory object they reference.

# Performance

This algorithm performs well when there are less than 500 candidate alarms. Alarms are only considered to be candidates for correlation when they have been created and/or updated in the last 2 hours (configurable).
