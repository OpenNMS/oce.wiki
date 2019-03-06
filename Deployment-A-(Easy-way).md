# Deployment A (Easy way)

In the simplest deployment, we can run _OCE_ as another service within the _OpenNMS_ core:
<img src="https://raw.githubusercontent.com/OpenNMS/oce/features/docs/docs/images/deployment_a.png" height="600">

In addition to _OpenNMS_ we also recommend setting up _Helm_ to view and manage the situations, as well as _Elasticsearch_ to maintain event and alarm history for training purposes.

In this deployment _OCE_ interfaces with _OpenNMS_ via the [OpenNMS Integration API (OIA)](https://github.com/OpenNMS/opennms-integration-api).

## Prerequisites

* An instance of OpenNMS Horizon 24.0.0 or greater

## OpenNMS Configuration

### Enable Syslogd

Enable Syslogd in `$OPENNMS_HOME/etc/service-configuration.xml`.
