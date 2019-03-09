# Deployment A (Easy way)

In the simplest deployment, we can run _OCE_ as another service within the _OpenNMS_ core:
<img src="https://raw.githubusercontent.com/OpenNMS/oce/features/docs/docs/images/deployment_a.png" height="600">

In addition to _OpenNMS_ we also recommend setting up _Helm_ to view and manage the situations, as well as _Elasticsearch_ to maintain event and alarm history for training purposes.

In this deployment _OCE_ interfaces with _OpenNMS_ via the [OpenNMS Integration API (OIA)](https://github.com/OpenNMS/opennms-integration-api).

## Limitations

1. OIA does not yet have interfaces that support retrieving topology information (i.e. links between nodes), so the graph will not reflect these.

## Prerequisites

* An instance of OpenNMS Horizon 24.0.0 or greater
* An Elasticsearch instance/cluster running 6.3.0 or greater

> If you don't already have a suitable Elasticsearch instance, you can try spinning one up using [Elastic's official Docker images](https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html).

## OpenNMS Configuration

### Enable OpenNMS Syslogd

Enable Syslogd in `$OPENNMS_HOME/etc/service-configuration.xml` by changing:
```
<service enabled="false">
    <name>OpenNMS:Name=Syslogd</name>
```

to:
```
<service>
    <name>OpenNMS:Name=Syslogd</name>
```

### Enable alarm history storage for Elasticsearch

From the Karaf shell, run:
```
config:edit org.opennms.features.alarms.history.elastic
config:property-set elasticUrl http://localhost:9200
config:update
```

> Update the URL accordingly to point to your Elasticsearch instance.

And install the feature using:
```
feature:install opennms-alarm-history-elastic
```



### Make the flow health check happy

The `opennms-flows` feature is installed by default, and the health check will fail no Elasticsearch server is configured.
You can choose to either uninstall the feature (using `feature:uninstall opennms-flows`)

```
config:edit org.opennms.features.flows.persistence.elastic
config:property-set elasticUrl http://localhost:9200
config:update
```

> Update the URL accordingly to point to your Elasticsearch instance.

### Validate your setup

Ensure that the Elasticsearch is properly configured, and all the other health checks are happy before proceeding.
In the Karaf shell, run:
```
health:check
```

You should see output similar to:
```
admin@opennms> health:check
Verifying the health of the container

Verifying installed bundles                                       [ Success  ]
Connecting to ElasticSearch ReST API (Flows)                      [ Success  ]
Number of active alarms stored in Elasticsearch (Alarm History)   [ Success  ] => Found 0 alarms.

=> Everything is awesome
```

## OCE Installation

### Setup YUM repository

OCE packages are currently available via a YUM repository hosted on packagecloud: https://packagecloud.io/opennms/plugin-snapshot

You can install the repository using:
```
echo '[opennms_plugin-snapshot]
name=opennms_plugin-snapshot
baseurl=https://packagecloud.io/opennms/plugin-snapshot/el/7/$basearch
repo_gpgcheck=1
gpgcheck=0
enabled=1
gpgkey=https://packagecloud.io/opennms/plugin-snapshot/gpgkey
sslverify=1
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
metadata_expire=300' > /etc/yum.repos.d/opennms-plugins.repo 
```

* TODO: We should mirror these repositories to https://yum.opennms.org/

### Install OCE

Install the package
```
yum -y install opennms-oce-plugin
```

From the Karaf shell, install the feature set:
```
feature:install oce-opennms-standalone
```

> We bundle many common features up together for ease of use. But you can also install these individually if for example you would like to run using a different _engine_.

### Verify

Run the health check again to verify that everything was loaded correctly:
```
health:check
```

* TODO: The "main" driver should also expose a health check

You can use enumerate the available graphs using:
```
oce:list-graphs
```

You should see output similar to:
```
admin@opennms> oce:list-graphs 
cluster: 0 situations on 0 vertices and 0 edges.
```

### Updating the plugin

```
# rpm -qa  | grep oce
opennms-oce-plugin-1.0.0-SNAPSHOT20190307013412.noarch
```

```
# yum update opennms-oce-plugin
```

```
# rpm -qa | grep oce
opennms-oce-plugin-1.0.0-SNAPSHOT20190307033810.noarch
```

```
feature:install $same_as_above
```

> Only works with 4.2.3 right now - need to wait for `jira/NMS-10539`

* TODO: If the OCE plugin is uninstalled, the configurations will be removed, so we may process un-formatted events for the duration of time at which the plugin was disabled. Can we find a way to halt Sink consumers while the operation is in progress? `opennms-sink:halt`.
