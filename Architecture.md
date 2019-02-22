# Architecture

## Components

![](https://raw.githubusercontent.com/OpenNMS/oce/features/docs/docs/images/architecture_components.png)

The component roles are as follows:
 * Datasource
   * Responsible for interacting with the monitoring system and providing a feed of alarms, inventory objects and situations.
 * Engine
   * Responsible for doing the actual correlation.
 * Driver
    * Responsible for connecting the _datasource_ and the _engine_.
